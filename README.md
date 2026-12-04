# sorrowless.syslog

Ansible role that installs [syslog-ng](https://www.syslog-ng.com) and configures
mutual TLS (mTLS) log shipping. Leaf certificates are issued by connecting to a
CA host prepared with [`sorrowless.ca`](https://github.com/sorrowless/ansible_ca).

The role creates a private key on each host, signs a CSR on the CA (private key
never leaves the host), installs the CA certificate and CRL, and deploys
server/client syslog-ng configs with `peer-verify(required-trusted)`.

Clients ship system syslog/journal (`s_src`) and, by default, almost all files
under `/var/log` (with exclusions for binary and rotated files).

## Requirements

| Component | Version |
| --- | --- |
| Ansible / ansible-core | 2.16+ (2.20+ recommended for Ubuntu 26.04 targets) |
| Collection | [`community.crypto`](https://docs.ansible.com/ansible/latest/collections/community/crypto/) `>=2.22,<3.0` |
| Target OS | Ubuntu 22.04 (jammy), 24.04 (noble), 26.04 (resolute) |
| CA role | [`sorrowless.ca`](https://github.com/sorrowless/ansible_ca) applied on `syslog_ca_host` before this role |
| Target packages | Installed by the role: `openssl`, `python3-cryptography`, `syslog-ng` |

Install the collection:

```bash
ansible-galaxy collection install -r requirements.yml
```

## How it works

1. Prechecks: Ubuntu version, `syslog_ca_host` present, CA passphrase set,
   exactly one inventory host with `is_syslog_server: true`.
2. Install packages (removes `rsyslog` if present).
3. Create TLS directories under `/etc/syslog-ng`.
4. Pull CA certificate and CRL from `syslog_ca_host`.
5. If this host has no valid leaf certificate: generate key + CSR locally,
   sign on the CA with `server_cert` or `client_cert`, install the certificate.
6. Deploy mTLS configs and restart syslog-ng.
   - Server: `conf.d/10-server.conf`
   - Client: `conf.d/10-client.conf` (+ `20-client-var-log.conf` when enabled)

```text
client / server  --CSR-->  CA host (sorrowless.ca)
client / server  <--cert-- CA host
client  --mTLS:6514-->  syslog server
```

## Log layout on the server

Remote logs land under `syslog_remote_log_dir` (default `/var/log/syslog-remote`):

```text
/var/log/syslog-remote/
  web01/
    sudo                     # from s_src (journal/syslog)
    sshd
    nginx/access.log         # from /var/log/nginx/access.log
    nginx/error.log
    molecule-app/test.log
```

`${HOST}` is the client hostname. `${PROGRAM}` is either the syslog program
name (`s_src`) or the path under `/var/log/` for file sources (the client
rewrites `FILE_NAME` into `PROGRAM` before shipping).

Find a host's logs:

```bash
grep -R 'error' /var/log/syslog-remote/web01/
find /var/log/syslog-remote/web01 -type f -name '*.log'
```

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `syslog_ca_host` | `""` | **Required.** Inventory hostname of the CA |
| `is_syslog_server` | `false` | Mark the central log server (exactly one host) |
| `syslog_server_address` | `""` | Address clients use; empty = discover from inventory |
| `syslog_cert_common_name` | `""` | Certificate CN/SAN; empty = server address or host IP |
| `syslog_port` | `6514` | TLS listen / connect port |
| `syslog_remote_log_dir` | `/var/log/syslog-remote` | Server store root (`${HOST}/${PROGRAM}`) |
| `syslog_client_collect_var_log` | `true` | Ship files under `/var/log` in addition to `s_src` |
| `syslog_client_var_log_dir` | `/var/log` | Base directory for file shipping |
| `syslog_client_var_log_filename_pattern` | `"*"` | `wildcard-file` filename pattern |
| `syslog_client_var_log_exclude_regexes` | journal, binaries, rotations… | Regex list matched against `FILE_NAME` |
| `client_common_configs` | ship `s_src` to server | Extra/override snippets for clients |
| `server_common_configs` | store under `syslog_remote_log_dir` | Snippets for the server |
| `client_additional_configs` | `[]` | Extra per-host client snippets |
| `server_additional_configs` | `[]` | Extra per-host server snippets |

Default file exclusions skip binary and rotated data (`journal/`, `wtmp`,
`*.gz`, rotated `*.1`, …) via regexes on `FILE_NAME`. Classic text mirrors of
the journal (`auth.log`, `syslog`, …) are **kept** for completeness; expect
some duplication with `s_src`. Narrow the set via
`syslog_client_var_log_exclude_regexes`.

File lines are read with `flags(no-parse)` so arbitrary application log text
is preserved as `MESSAGE` (syslog-format parsing would otherwise drop it).

CA signing uses `hostvars[syslog_ca_host].ca_privatekey_password`. Set the same
value you used for `sorrowless.ca` (preferably via Ansible Vault).

See [`defaults/main.yml`](defaults/main.yml) for the full list.

## Example playbook

```yaml
- name: Bootstrap TLS CA
  hosts: log_ca
  become: true
  vars:
    ca_privatekey_password: "{{ vault_ca_password }}"
  roles:
    - role: sorrowless.ca

- name: Configure syslog-ng with mTLS
  hosts:
    - log_server
    - log_clients
  become: true
  vars:
    syslog_ca_host: log_ca
  roles:
    - role: sorrowless.syslog
```

Inventory sketch:

```yaml
# host_vars/log_ca.yml
ca_privatekey_password: "{{ vault_ca_password }}"

# host_vars/log_server.yml
is_syslog_server: true

# host_vars/log_clients (group)
is_syslog_server: false
```

### Narrow or extend file collection

```yaml
# Drop noisy / duplicate paths (regex against FILE_NAME)
syslog_client_var_log_exclude_regexes:
  - "/journal(/|$)"
  - "/private(/|$)"
  - "/wtmp$"
  - "/btmp$"
  - "/lastlog$"
  - "/faillog$"
  - "\\.gz$"
  - "\\.xz$"
  - "/auth\\.log$"       # avoid journal duplicate
  - "/syslog$"
  - "/kern\\.log$"

# Or disable file shipping entirely (s_src only)
syslog_client_collect_var_log: false
```

### Extra sources beyond /var/log

```yaml
client_additional_configs:
  - |
    source s_app {
      file("/opt/myapp/logs/app.log" follow-freq(1) program-override("myapp"));
    };
  - |
    log {
      source(s_app);
      destination(d_logserver);
    };
```

## Idempotence and upgrades

- Re-running the role keeps an existing leaf certificate when
  `openssl verify` against the local CA trust store succeeds.
- CA certificate and CRL are refreshed from the CA host on every run.
- Private keys are generated on the target and never copied to the CA.

### Breaking changes from the previous version

- Certificates are issued automatically via `syslog_ca_host`; manual CSR
  playbooks and `push_ca_cert` / `local_ca_cert_dir` are gone.
- Leaf files are fixed names: `syslog.key` / `syslog.crt` (no IP in the path).
- Clients collect `/var/log` files by default (`20-client-var-log.conf`).
- mTLS uses `peer-verify(required-trusted)` on both sides.
- Modules require the `community.crypto` collection; no `pip install`.
- Supported platforms are Ubuntu 22.04 / 24.04 / 26.04 only.
- `rsyslog` is removed when present before installing `syslog-ng`.

## Testing with Molecule

Place this repository next to `sorrowless.ca` (same parent directory), then:

```bash
pip install "ansible-core>=2.20" molecule "molecule-plugins[docker]" docker
export MOLECULE_DISTRO=24.04   # or 22.04 / 26.04
molecule test
```

The scenario brings up `ca`, `syslog-server`, and `syslog-client`, applies
`sorrowless.ca`, applies this role, checks idempotence, and verifies that both a
`logger` line and a `/var/log/...` file line arrive on the server over mTLS.

CI runs the same matrix on GitHub Actions (`.github/workflows/molecule.yml`).

## License

Apache 2.0

## Author

[Stan Bogatkin](https://sbog.ru)
