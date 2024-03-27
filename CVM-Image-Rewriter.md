## 1. Overview

The confidential VM guest can be customized as follows:

![](https://github.com/cc-api/confidential-cloud-native-primitives/blob/main/docs/cvm-customizations.png)

| Name | Type/Scope | Description |
| ---- | ---------- | ----------- |
| Launch Identity | Config | MROwner, MRConfig, MROwnerConfig |
| VM Configuration | Config | vCPU, memory, network config |
| Secure Boot Key | OVMF | the PK/DB/KEK for secure boot or Linux MoK |
| Config Variable | OVMF | the configurations in variable |
| Grub | Boot Loader | Grub kernel command, Grub modules |
| initrd | Boot Loader | Customize build-in binaries |
| IMA Policy | OS | Policy via loading systemd |
| Root File System | OS | RootFS customization |

## 2. Design

It is based on the [cloud-init](https://cloudinit.readthedocs.io/en/latest/)
framework, and the whole flow was divided into three stages:

- **Pre Stage**: prepare to run cloud-init. It will collect the files for target
  image, meta-data/x-shellscript/user-data for cloud-init's input.
- **Cloud-Init Stage**: it will run cloud init in sequences of
  - Generate meta files via `cloud-init make-mime`
  - Generate `ciiso.iso` via `genisoimage`
  - Run cloud-init via `virt-install`
- **Post Stage**: clean up and run post check

![](https://github.com/cc-api/confidential-cloud-native-primitives/blob/main/docs/cvm-image-rewriter-flow.png)


### 2.1 Design a new plugin

A plugin is put into the directory of [`plugins`](/tools/cvm-image-rewriter/plugins/),
with the number as directory name's prefix. So the execution of plugin will be
dispatched according to number sequence for example `99-byebye` is the final one.

A plugin includes several customization approaches:

1. File override: all files under `<plugin directory>/files` will be copied into the
corresponding directory in the target guest image.
2. Pre-stage execution on the host: the `<plugin directory>/pre-stage/host_run.sh` will be
executed before cloud-init stage.
3. cloud-init customization: please put the config yaml in `<plugin directory>/cloud-init/cloud-config`,
and put the scripts in `<plugin directory>/cloud-init/x-shellscript`.

Please refer to [the sample plugin](https://github.com/cc-api/confidential-cloud-native-primitives/tree/main/tools/cvm-image-rewriter/plugins/97-sample).