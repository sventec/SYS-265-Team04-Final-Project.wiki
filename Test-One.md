# Test One

Test one is a test of the redundant AD infrastructure in our environment, which can also be used to prove the AD environment works correctly by interacting with the domain in the process of testing.

## Test Procedure

1. Either DC1 or DC2 is either powered off completely, or has their network adapter disconnected in vCenter. Either choice would completely disconnect the DC from the network, thus causing ADDS to rely entirely on the remaining DC.
2. Attempt to login on any number of domain joined machines, such as W1, W2, MGMT1, etc. as a domain user, such as a named admin account.
3. After login has completed, send Ctrl + Alt + Del and select Change a password.
4. Attempt to change the domain user's password, which should complete without issue.
    1. If this does not complete, AD replication is not properly configured.
    2. Simply logging in is not a sufficient test, as Windows machines can cache previously known AD account passwords.
    3. Thus, if the account has been used before, login can be successful without contact to the domain.
    4. However, a password change will only complete if connection to the domain can be established.
5. On the machine, verify that redundant DNS is working by attempting to resolve via a `ping` test (see below), or by loading a webpage, etc.
6. If the login, password change, and Step 5 were all successful, redundant DCs are working without issue.

### Requirement 1.1 Additional Testing

To satisfy requirement 1.1, test that internet connectivity is present on each machine by initiating a `ping` request to an external service by hostname. This will test name resolution. Additionally, `ping` tests between internal resources using hostname and IP address may be attempted. Below is an example of a successful `ping` request indicating connectivity:

![image](https://user-images.githubusercontent.com/18218761/161408225-075d0632-ce2d-4c5b-8818-e5995f6b785c.png)

Ping request 1 in the image tests internal connectivity and DNS resolution (using our redundant DCs). Ping request 2 tests external connectivity and DNS resolution.