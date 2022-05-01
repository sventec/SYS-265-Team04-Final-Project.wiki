# Test Five

Test five is a test of the Docker installation running on `docker`, verifying functionality of both Docker and the service running within Docker.

## Test Procedure

1. On `docker`, execute `docker ps` to verify that the created container is running.
2. As the container used contains a web service, access the service at `http://docker01-fosc:8080/` from either W1 or W2 and verify that it is accessible.
3. Assuming the container is both running (step 1) and the service is accessible (step 2), Docker is properly configured.

Here is an example screenshot of the Cockpit service running on `docker`:

![image](https://user-images.githubusercontent.com/18218761/166157851-c4a8ebc7-0381-4150-ba83-a37d8ce5e7e5.png)

And of `docker ps`:

![image](https://user-images.githubusercontent.com/18218761/166157873-dd0a2014-a63a-42db-98b4-e553d79b6b05.png)
