# enclave-console

> Admin web console for Enclave: users, device approvals, VPN and client config, servers, backups and audit log.

**Status:** planned. Design is specified; implementation has not started yet.

## What it is

The admin web console. It manages users, device approvals (one-time or expiring), VPN, client, terminal-server, file-server and backup configuration, and shows logs and audit trails. Login with FIDO2/passkeys only; critical actions need a fresh key touch, with optional four-eyes approval.

enclave-console is one component of **[Enclave](https://github.com/enclave-system)**, a high-security operating system ecosystem
in which sensitive data never leaves a sealed network. All Enclave systems are built on
[enclave-base](https://github.com/enclave-system/enclave-base): a hardened Linux kernel, Secure Boot with own keys,
a signed unified kernel image, a dm-verity protected read-only `/usr` and TPM-bound, integrity-protected encrypted state.

## Principles

- Data never leaves the enclave network.
- Everything is encrypted, at rest and in transit.
- No package manager, no login shell, no writable system on production devices.
- Fail closed: any integrity or policy violation powers the system off.
- User interfaces are multilingual (English and German first) and support dark and light mode.

## Branches

- `main`: stable, released state.
- `dev`: integration branch; feature branches merge here first.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0, see [LICENSE](LICENSE). Derivative works must keep the [NOTICE](NOTICE) file and credit Enclave as their origin.
