# Notes — hw01-toolchain

## Toolchain & Build Commands

- **Toolchain:** Bootlin AArch64 glibc stable toolchain (`aarch64--glibc--stable-2026.08-1`, prefix `aarch64-linux-`).
- **Host:** `x86_64` Linux.
- **Target:** 64-bit ARM (`aarch64-linux-gnu`).

### Reproducible CLI Commands (Clean Build & Host Verification)

```bash
export PATH="<path-to-bootlin-toolchain>/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-

make clean
make
file hello libmessage.so
"${CROSS_COMPILE}readelf" -d hello
"${CROSS_COMPILE}readelf" -d libmessage.so
"${CROSS_COMPILE}readelf" --dyn-syms hello
"${CROSS_COMPILE}readelf" --dyn-syms libmessage.so

## Optional Target Run (RPI3)
### Host Commands
```bash
$ scp hello libmessage.so parla@192.168.50.151:~/hello-test/
$ ssh parla@192.168.50.151
### Target Commands & Output
```bash
$ cd ~/hello-test
$ chmod +x hello
$ ./hello
Hello from a shared library!