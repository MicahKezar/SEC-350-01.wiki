## Setting Up WKS01

First things first, we just had to set our static ip, gateway, dns, etc.

Then we had to create a new Administrative User on the machine. To do this, open up PowerShell. 

For a new user, the command is ```New-LocalUser -Name "Name"```

To make a user an Administrator, the command is ```Add-LocalGroupMember -Group "Administrators" -Member "Name"```











# Useful Commands

## VyOS

### Changing your password
```set system login user [username] authentication plaintext-password [password]```