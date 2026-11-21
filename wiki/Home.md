# SigmaOS-fuse

SigmaOS integration component for **FUSE userspace filesystem**.

## Commands

```bash
sigmaos-fuse install   # install package + deploy defaults
sigmaos-fuse deploy    # copy config templates to $HOME
sigmaos-fuse status    # binary/package/config report
sigmaos-fuse reset     # remove deployed config
sigmaos-fuse open      # launch the application
```

## Design

- Shell-based component manager (Omarchy-style per-app repos)
- Secure defaults; no secrets stored
- Deterministic `test.sh` with isolated `$HOME`
