# Test Six

Test six is a test of the application deployed to `util` using an [Ansible playbook](https://github.com/sventec/SYS-265-Team04-Final-Project/wiki/Domain-Joined-Linux-Setup#installing-apache-via-ansible).

## Test Procedure

1. As Apache was installed on `util`, we can verify that the service is running using a web browser. On any GUI-based machine, open a web browser.
2. From the web browser, navigate to `http://util-fosc/`, and verify that the Apache default page is shown (example below).
3. If the default page is displayed, then Apache was successfully installed and configured via the [Ansible playbook](https://github.com/sventec/SYS-265-Team04-Final-Project/blob/main/util-playbook/util-playbook.yml).

Example screenshot of the Apache default page on `util`:

![image](https://user-images.githubusercontent.com/18218761/166158185-32904e5f-c6f8-42b0-8580-48c2c57aa97e.png)
