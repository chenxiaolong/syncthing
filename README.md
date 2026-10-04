This repo contains a fork of syncthing used by [BasicSync](https://github.com/chenxiaolong/BasicSync).

Changes:
* Added the ability to pause all network activity and shut down listening sockets without persisting any changes to the config.
* (`>=v2.1.1-basicsync.1`) Added support for writing support bundles to a different directory and with group read/write permissions.
* (`>=v2.1.1-basicsync.2` && `<v2.1.3-basicsync.0`) Allow inotify on Android amd64 (requires https://github.com/chenxiaolong/golang-x-sys/tree/v0.46.0-basicsync.0 to avoid seccomp blocking syscall).
* (`>=v2.1.5-basicsync.1` && `<v2.1.5-basicsync.3`) Overwrite synced files in place to prevent Android (after September 2026 security patches) from revoking other apps' permissions to the files.
* (`>=v2.1.5-basicsync.3`) Allow resetting Syncthing's proxy settings at runtime. This does not include resetting `net/http` and `golang.org/x/net/proxy`'s environment variable cache.

The commits are published as part of the `<version>-basicsync.<revision>` tags.
