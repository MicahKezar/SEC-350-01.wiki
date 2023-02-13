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

## Disable Firewall Rules
```set firewall name [FirewallName] rule [#] disable```

## Re-enable a disabled Firewall Rule
```delete firewall name [FirewallName] rule [#] disable```

## Enabling Firewall Rules within certain timeframes
```
set firewall name [FirewallName] rule [#] time starttime [Time in UTC. Example: 19:20:00]
set firewall name [FirewallName] rule [#] time stoptime [Time in UTC. Example: 19:30:00]
```

# Windows PowerShell

### Create New User
```New-LocalUser -Name "Name"```
### Make A User Administrator
```Add-LocalGroupMember -Group "Administrators" -Member "Name"```