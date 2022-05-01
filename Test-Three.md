# Test Three

This is a test verifying that Ansible is able to communicate with all nodes on the network that will be managed with Ansible.

## Test Procedure

Before executing any commands, verify that the current Ansible working directory on MGMT2 is `other-reqs-playbook`, available [here](https://github.com/sventec/SYS-265-Team04-Final-Project/tree/main/other-reqs-playbook). This ensures that the proper hosts file and user (set in `ansible.cfg`) are being used.

1. On MGMT2, verify that the above git repository is cloned and up to date, and that the working directory is correct.
2. On MGMT2, execute the command `ansible -m uptime -i hosts -k all`
3. Verify that all hosts returned a successful uptime output result, meaning all hosts are reachable. Note that uptime is used as the `ping` module requires a python interpreter be installed on the system.

Screenshot of a successful Ansible interactive command:

