# Test One

Test one is a test of the redundant AD infrastructure in our environment, which can also be used to prove the AD environment works correctly by interacting with the domain in the process of testing.

## Test Procedure

1. Either DC1 or DC2 is either powered off completely, or has their network adapter disconnected in vCenter. Either choice would completely disconnect the DC from the network, thus causing ADDS to rely entirely on the remaining DC.
2. Attempt to login on any number of domain joined machines, such as W1, W2, MGMT1, etc. as a domain user, such as a named admin account.
    1. If this domain user has logged into the test device before, cached credentials must first be cleared.
    2. 
3. test