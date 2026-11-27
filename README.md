# ansible-secure-sshd

Ansible role for configuring OpenSSH server algorithms, host key types and
Diffie-Hellman moduli, and hiding Debian version information in the SSH banner.

### Requirements

The role requires `ansible-core` 2.19 or newer.

The role requires a running OpenSSH server with host keys. Run with privileges
to modify the SSH configuration and restart the `ssh` service. Each group in
the chosen profile must include an algorithm enabled by default on the
installed daemon.

### Example playbook

```yaml
---
- hosts: server1
  become: true
  roles:
    - role: sunfoxcz.secure-sshd

- hosts: server1
  become: true
  roles:
    - role: sunfoxcz.secure-sshd
      sshd_allowed_key_types:
        - ed25519
      sshd_available_settings:
        my_config:
          KexAlgorithms:
            - curve25519-sha256@libssh.org
          Ciphers:
            - chacha20-poly1305@openssh.com
          MACs:
            - hmac-sha2-512-etm@openssh.com
      sshd_use_settings: my_config
```

### What this role does

 * Reads the installed daemon's default `KexAlgorithms`, `Ciphers` and `MACs` in
   one `sshd -T -f /dev/null` query. Sets `sshd_supported_algorithms` to these
   defaults and `sshd_enabled_algorithms` to their intersection with the
   selected profile, in profile order. A group with no common algorithm fails
   before any SSH configuration is written.
 * Offers supported hybrid post-quantum key exchange followed by elliptic
   curve alternatives in both bundled profiles. The default `mozilla_modern`
   uses encrypt-then-MAC algorithms. The `mozilla_intermediate` profile also
   allows traditional HMAC-SHA2 for compatibility.
 * Enables existing `ED25519`, `ECDSA` and `RSA` host keys by default and removes
   explicit `DSA` host key entries from `sshd_config`.
 * Filters an existing `moduli` file using the minimum size from the profile.
   The default profile removes Diffie-Hellman moduli smaller than 3072 bits.
 * Sets `DebianBanner no` on Debian-family systems to hide Debian version
   information in the SSH identification banner. Other OS families skip this
   task.
 * Validates the complete SSH configuration before restarting the service.

The existing `tasks/key_strength.yml` file is not imported by the role.

### Optional settings

| Name | Default value | Purpose |
|------|---------------|---------|
| `sshd_key_types` | `ed25519`, `ecdsa`, `rsa`, `dsa` | Host key types managed by the role. |
| `sshd_allowed_key_types` | `ed25519`, `ecdsa`, `rsa` | Managed host key types to enable; other managed types have their explicit entries removed. |
| `sshd_config_directory` | `/etc/ssh` | Directory containing `sshd_config`, its drop-ins and the optional `moduli` file. |
| `sshd_key_directory` | `/etc/ssh` (`/var/ssh` for SmartOS) | Directory containing existing host keys. |
| `sshd_binary` | `/usr/sbin/sshd` (`/usr/lib/ssh/sshd` for SmartOS) | OpenSSH daemon binary used for validation. |
| `sshd_smartos_persistent_config_directory` | `/usbkey/ssh` | Persistent SmartOS directory backing the active SSH configuration. |
| `sshd_use_settings` | `mozilla_modern` | Key of the selected algorithm profile. |
| `sshd_available_settings` | See defaults | Profiles containing ordered allowlists for `KexAlgorithms`, `Ciphers` and `MACs`. |
| `sshd_moduli_min_size` | Profile value, or `3071` for profiles without one | Minimum value of the OpenSSH `moduli` size field, which is one less than the bit length. |
| `sshd_distro_settings` | SmartOS host key directory and binary overrides | Distribution-specific defaults. |

On Ubuntu, the role writes `sshd_config.d/00-sunfox.conf` and migrates the
global directives into it. On SmartOS, it uses the same drop-in when the SSH
directory is writable, backed by the persistent directory, and the platform
daemon accepts `Include`. The SmartOS platform role uses a separate drop-in
for authentication. On hosts without drop-in support, the roles edit the
main configuration.

Algorithms compiled into OpenSSH but disabled by default are outside the
detected lists. The role refreshes its host facts whenever the daemon is
available, including in check mode.

See all options and exceptions in [default variables](defaults/main.yml).

### License

Licensed under MIT license. See [LICENSE](LICENSE.md) for details.
