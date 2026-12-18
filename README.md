# vm-runner

`vmrun` is a Bash command-line tool for starting and managing a QEMU virtual machine. It reads YAML configuration with Mike Farah's `yq` v4 and uses QEMU's Unix monitor socket for VM controls.

## Requirements

- Bash
- Mike Farah `yq` v4
- `qemu-system-x86_64` and `qemu-img`
- `socat` (for stop, status, reset, and network information commands)
- KVM support enabled on the host

Install the packages for your Linux distribution. Make sure the `yq` executable is Mike Farah's version 4; other programs named `yq` may not support the commands used here.

## Configuration

The script looks for `vmrun_config.yml` in the current directory by default. You can instead provide a config path with `--config` (or `-c`). The example file [vmrun_config.example.yml](vmrun_config.example.yml) shows the supported structure:

```yaml
project_name: "k3"

resources:
  ram: "4G"
  cpus: 2

vm:
  directory: "./vm/"
  bridge_name: "br0"
  interface: "eth0"
  tap_interface: "tap0"

services:
  - name: ssh
    host_port: "8022"
    vm_port: "22"
  - name: api
    host_port: "9090"
    vm_port: "9090"
```

`project_name` determines the VM name and disk image names. The main disk used to start the VM is `<vm.directory><project_name>_snapshot.qcow2`; `snapshot` creates that overlay from `<vm.directory><project_name>.qcow2`. Other `.qcow2` files in the VM directory are attached as additional disks. Keep the trailing slash on `vm.directory`, because the script appends filenames directly.

Each `services` entry maps a host TCP port to a VM TCP port. The sample forwards host port `8022` to VM port `22`, so connect with `ssh -p 8022 user@localhost` (replace `user` with an account on the VM).

The current QEMU command uses user-mode networking and these port forwards. The bridge and TAP settings are read from the configuration, but normal VM startup does not set up a bridge.

## Usage

Pass configuration options before the command:

```bash
./vmrun --config vmrun_config.example.yml start
./vmrun --config vmrun_config.example.yml --ram 8G start
```

Available commands:

- `snapshot`: Create the main disk's qcow2 overlay from the base image.
- `start`: Start the VM.
- `stop`: Send shutdown and quit commands through the QEMU monitor.
- `status`: Show the VM status from the monitor.
- `reset`: Reset the VM.
- `netinfo`: Show QEMU user-network information.
- `check-bridge`: Create/configure the bridge and TAP device described by the config. This requires network administration privileges and is not needed for user-mode networking.

The supported command-line overrides are `--project-name`, `--ram`, `--cpus`, `--vm-dir`, `--bridge-name`, `--interface`, and `--tap`.

## Disk setup

For the example config, put a base disk at `./vm/k3.qcow2`, then create its snapshot overlay:

```bash
./vmrun --config vmrun_config.example.yml snapshot
```

This creates `./vm/k3_snapshot.qcow2`, which `start` uses as the main disk. The VM directory and base image must already exist.
