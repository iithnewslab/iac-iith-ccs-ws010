To setup ethernet interfaces, vlan interfaces, bridge interfaces on the NFV server
```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e "target_host=ccs-ws010" playbooks/setup_ethernets.yml
```

```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e "target_host=ccs-ws010" playbooks/setup_bridges.yml
```

To download qcow2 image to the host (bare-metal server or workstation)
```
# cd /var/lib/libvirt/images/
$ wget https://cdimage.debian.org/images/cloud/bookworm/20260210-2384/debian-12-generic-amd64-20260210-2384.qcow2
```

To setup NAT and VPN router VMs
```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host=ccs-ws010' -e '{"vms_to_provision": ["natrtr", "vpnrtr"]}' playbooks/setup_vms.yml
```

```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host="natrtr"' -e 'ansible_ssh_common_args="-o ProxyJump=maruthisi@198.18.0.110"' playbooks/setup_nat_router_using_linux_kernel.yml
```

```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host="vpnrtr"' -e 'ansible_ssh_common_args="-o ProxyJump=maruthisi@198.18.0.110"' playbooks/setup_wg_vpn_router_using_linux_kernel.yml
```

To setup Core router and DNS server LXDs
```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host=ccs-ws010' -e '{"lxds_to_provision": ["coresw", "dnssrv"]}' playbooks/setup_lxds.yml
```

```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host="dnssrv"' -e 'ansible_ssh_common_args="-o ProxyJump=maruthisi@198.18.0.110"' playbooks/setup_dns_server_bind9.yml
```


```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host="coresw"' -e 'ansible_ssh_common_args="-o ProxyJump=maruthisi@198.18.0.110"' playbooks/setup_core_router_using_linux_kernel.yml
```

To setup hosts in LAN
```
$ ansible-playbook -i ~/iac-iith-ccs-ws010/inventory/hosts.yml -e 'target_host=ccs-ws010' -e '{"lxds_to_provision": ["lanhost0", "lanhost1"]}' playbooks/setup_lxds.yml
```


