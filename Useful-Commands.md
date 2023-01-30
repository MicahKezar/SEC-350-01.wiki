# VyOS

### Changing your password
```set system login user [username] authentication plaintext-password [password]```

### Set hostname
```set system host-name [hostname]```

### Configure interface
```set interfaces ethernet [eth#] address [IP/MASK]```

### Configure interface description
```set interfaces [eth#] description [ABC]```

### Set Gateway
```set protocols static route 0.0.0.0/0 next-hop [IP]```

### Set DNS 
```set system name-server [IP]```

# Windows PowerShell

### Create New User
```New-LocalUser -Name "Name"```
### Make A User Administrator
```Add-LocalGroupMember -Group "Administrators" -Member "Name"```