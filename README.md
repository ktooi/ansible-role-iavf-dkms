# Ansible Role: `iavf_dkms`

This role builds and installs Intel's Adaptive Virtual Function Ethernet driver with DKMS. The default release, `v4.13.78`, builds against the Proxmox kernel `7.0.14-31-pve`. Driver `4.12.5` fails to compile against that kernel's ethtool timestamp API. [Intel release notes](https://github.com/intel/ethernet-linux-iavf/releases/tag/v4.13.78)

## Requirements

Install Git, DKMS, the build toolchain and headers for the target kernel. On Proxmox VE, the matching header package is `proxmox-headers-<kernel-release>`.

## Role variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `iavf_driver_version` | `"4.13.78"` | Driver version registered with DKMS |
| `iavf_driver_git_tag` | `v{{ iavf_driver_version }}` | Intel Git tag or revision |
| `iavf_kern_version` | `{{ ansible_facts['kernel'] }}` | Full kernel release to build and install for |
| `iavf_force_dkms_install` | `false` | Force a rebuild and installation for this driver and kernel |

The repository ships the Git installer. Deployments that supply their own source or RPM installer can select the corresponding task file with `iavf_install_type`.

## Example playbook

```yaml
- name: Install iavf
  hosts: all
  roles:
    - iavf_dkms
```

When upgrading, check inventory and play variables for an explicit `iavf_driver_version` or `iavf_driver_git_tag` pin. Recent Intel tags ship a tracked `dkms.conf`. The role puts its settings in a version-specific `/etc/dkms` override and keeps the checkout clean. If an older role run already edited that tracked file, review the checkout's `git diff -- dkms.conf` before restoring the vendor copy. Older releases use a generated configuration in the source tree.

The role installs the kernel module. It disables Intel's packaging hooks that manage firmware and rebuild the initramfs, including when the target kernel differs from the running kernel.

## Verify the installation

For the reported PVE kernel, these commands show the DKMS installation and the module available on disk.

```sh
dkms status iavf/4.13.78 -k 7.0.14-31-pve
modinfo -k 7.0.14-31-pve -F version iavf
```

A running interface picks up the new driver when the module is next loaded. Use `ethtool -i <vf-interface>` to check the active driver version.

For integration testing, install the role as `iavf_dkms` in your Ansible roles path. Add a disposable host with the target kernel and matching headers to the `iavf_test` inventory group. The test installs the driver and checks the module version and kernel ABI on disk.

```sh
ansible-playbook -i test-inventory tests/verify.yml -e iavf_kern_version=7.0.14-31-pve
```

## License

MIT
