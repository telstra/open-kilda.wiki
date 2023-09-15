# Ratio

OpenKilda functional tests are based on lab-service which spawns virtual network typologies for testing purposes. However not all features of hardware switches are available there. One of them is VXLAN transit encapsulation. This limits amount of functional tests that could be run against pull requests and limit local testing possibilities. This page is a guide that explains how to enable vxlan for testing on a machine with ovs virtual topologies.

# Description

Lab services starts new docker container that run ovs under the hood and build network topology. However ovs also has its own kernel module that should be also patched to unlock VXLAN. _NB: module should be inserted in a host, not in container._

# Steps

## If your host kernel is 5.8 and below:
* Fetch ovs from [here](https://github.com/timofei-durakov/ovs) and switch to tag `kilda.v2.15.1.3`
* Follow [this guide](https://docs.openvswitch.org/en/latest/intro/install/general/#obtaining-open-vswitch-sources) that explains how to build ovs from source, e.g.:
    - `./boot.sh`
    - `./configure --with-linux=/lib/modules/$(uname -r)/build`
    -  `make -j 8`
    - `sudo make modules_install`
    - Execute the following snippet. This will update the depmod.d config with(`/etc/depmod.d/openvswitch.conf`) and run `depmod -a`.

```bash
config_file="/etc/depmod.d/openvswitch.conf"
for module in datapath/linux/*.ko; do
  modname="$(basename ${module})"
  echo "override ${modname%.ko} * extra" >> "$config_file"
  echo "override ${modname%.ko} * weak-updates" >> "$config_file"
  done
depmod -a
```

```
override openvswitch * extra
override openvswitch * weak-updates
override vport-geneve * extra
override vport-geneve * weak-updates
override vport-gre * extra
override vport-gre * weak-updates
override vport-lisp * extra
override vport-lisp * weak-updates
override vport-stt * extra
override vport-stt * weak-updates
override vport-vxlan * extra
override vport-vxlan * weak-updates
```
* Insert them on a host machine using `modprobe openvswitch`
* Un comment the 'ovs_vxlan: true' line in https://github.com/telstra/open-kilda/blob/0f1f088ac5f0e043e897652e5fee70a770161d0f/confd/vars/main.yaml#L239

## If your host kernel is newer then 5.8 then you need to patch your kernel instead, since all kernel modules are part of linux kernel, not a part of ovs starting from 5.8:
* Install all required packets
```
sudo apt-get install build-essential linux-source bc kmod cpio flex libncurses5-dev libelf-dev libssl-dev libncurses-dev bison 
sudo apt update
sudo apt install -y dwarves
```
* Unpack source code or `tar xavf /usr/src/linux-source-5.11.0.tar.bz2` or clone them from github `git clone --depth 1 --branch v5.11 git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git`


* Apply [patch](https://gist.githubusercontent.com/timofei-durakov/3916b3f076b5994f48091c6616fdd372/raw/8ab26df520a39342619b19060d339dd939f30005/ovs_kernel.patch)

`patch -p1 < ../ovs_kernel.diff `

* Copy your local config
``cat /boot/config-`uname -r` > .config``

* Build deb packages
`make bindeb-pkg -j 8`

* Install new kernel

```
sudo dpkg -i linux-headers-5.11.22_5.11.22-1_amd64.deb 
sudo dpkg -i linux-image-5.11.22_5.11.22-1_amd64.deb
```

* Reboot

If all went well, patched kernel will allow you to use VXLAN in testing scenarios.


