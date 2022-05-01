# Test Six

Test six is a test of the AD environment, specifically verifying that all required computers are domain joined.

## Test Procedure

1. On a domain joined Windows machine, execute the following PowerShell commandlet to list all computers joined to the domain: `Get-ADComputer -Filter *`. For abbreviated output showing only the machine hostname, execute `Get-ADComputer -Filter * | Select-Object Name`.
2. Check the output to verify it contains the following machines, by hostname:
  - dc01-fosc
  - dc02-fosc
  - dfs01-fosc
  - dfs02-fosc
  - mgmt01-fosc
  - util-fosc
  - wks01-fosc
  - wks02-fosc
3. If the output contains all hostnames above, those machines are successfully connected to the domain.

Example output of PowerShell commandlet:

![image](https://user-images.githubusercontent.com/18218761/166158547-3511b817-9b1d-4b9c-a9d1-4ce4f8c6837f.png)
