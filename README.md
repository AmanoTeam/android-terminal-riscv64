# Android Terminal on RISC-V

This is a minimal Android RISC-V system root packaged as a Docker container. It includes the Bionic C library and core system shell utilities.

## Usage

Set up the emulation layer using binfmt:

```
apt install binfmt-support qemu-user-static
```

Build the image and then create the container:

```
docker build -t android-terminal:riscv "${PWD}"
docker run -ti --privileged android-terminal:riscv
```
