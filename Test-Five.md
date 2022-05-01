# Test Five

Test five is a test of the Docker installation running on `docker`, verifying functionality of both Docker and the service running within Docker. It additionally tests the application deployed to `util` using an [Ansible playbook](https://github.com/sventec/SYS-265-Team04-Final-Project/wiki/Domain-Joined-Linux-Setup#installing-apache-via-ansible).

## 5.1: Test Procedure

1. On `docker`, execute `docker ps` to verify that the created container is running.
2. As the container used contains a web service, access the service at `http://docker01-fosc:8080/` from either W1 or W2 and verify that it is accessible.
3. Assuming the container is both running (step 1) and the service is accessible (step 2), Docker is properly configured.

Here is an example screenshot of the Cockpit service running on `docker`:

![image](https://user-images.githubusercontent.com/18218761/166157851-c4a8ebc7-0381-4150-ba83-a37d8ce5e7e5.png)

And of `docker ps`:

![image](https://user-images.githubusercontent.com/18218761/166157873-dd0a2014-a63a-42db-98b4-e553d79b6b05.png)

## 5.2: Test Procedure

1. As Apache was installed on `util`, we can verify that the service is running using a web browser. On any GUI-based machine, open a web browser.
2. From the web browser, navigate to `http://util-fosc/`, and verify that the Apache default page is shown (example below).
3. If the default page is displayed, then Apache was successfully installed and configured via the [Ansible playbook](https://github.com/sventec/SYS-265-Team04-Final-Project/blob/main/util-playbook/util-playbook.yml).

Example screenshot of the Apache default page on `util`:

![image](https://user-images.githubusercontent.com/18218761/166158185-32904e5f-c6f8-42b0-8580-48c2c57aa97e.png)
