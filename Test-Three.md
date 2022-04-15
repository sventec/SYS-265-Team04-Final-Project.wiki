# Test Three

This is a test verifying that Ansible is able to communicate with all nodes on the network that will be managed with Ansible.

## Test Procedure

Before executing any commands, verify that the Ansible inventory file is up-to-date with all hosts that will be used in this test:

```
dc01-fosc
dc02-fosc
mgmt01-fosc
dhcp01-fosc
dhcp02-fosc
util-fosc
dfs01-fosc
dfs02-fsoc
```

1. On MGMT2 (the Ansible controller), ensure there is an inventory file `inventory.txt` that contains all the hosts specified above.
2. On MGMT2, execute the command `ansible all -a ping -i inventory.txt`
3. Verify that all pings returned a successful `pong` result, meaning all hosts are reachable.
