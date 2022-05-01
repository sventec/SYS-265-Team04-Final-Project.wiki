# Test Four

Test four is a test of the requisite extra Ansible steps required by the build specification.

## Test Procedure

Each of the three components of this test are verified separately.

### Verify Linux User

1. On **util**, attempt to execute `su ansibleuser` with the password given (in hashed form) in the playbook.
2. If this user can be logged into, then it was created without issue.
3. Remove the user with `deluser` to not interfere with future testing.

### Verify Windows User

1. On **MGMT1**, open Active Directory Users and Computers and verify that the newly created user appears with other users.
2. If the user appears, then it was successfully created by Ansible.
3. Remove the user in ADUC to not interfere with future testing.

### Verify Apt Package Installation

1. On **docker**, check that the `sudo` binary was installed with: `which sudo`
2. If sudo is present on the machine, then it was successfully installed with `apt`.

Below is an example screenshot of successful execution of the ["other requirements" playbook](https://github.com/sventec/SYS-265-Team04-Final-Project/blob/main/other-reqs-playbook/other-reqs.yml), verifying all the above tests:

![image](https://user-images.githubusercontent.com/18218761/166136667-8c7965bf-2836-424f-9c1c-76cddd6777d1.png)
