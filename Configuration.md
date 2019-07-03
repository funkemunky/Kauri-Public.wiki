Configuring Kauri is a dream most of the time. However, there are some times where it can get pretty confusing. Here is documented what every field of the config does and changed. All examples are the default configuration.

# Executable Commands
Here you can implement one or more commands that Kauri will automatically fire when a player reaches the executable threshold. An executable threshold is the maxVL of a check. Once this violation level is reached, it will run the commands configured in this section.

### Example
```
executableCommand:
- ban %player% [Kauri] Unfair Advantage
```

# Alerts
This is where you can configure how you want to be alerted when someone is cheating. From changing the prefix and message, to whether or not you want to run the alerts like it's a test server.

***

### Alerts Prefix
This is what will be put in the alert message with the placeholder `%prefix%`

#### Example
```
alerts:
  prefix: '&8[&6&lKauri&8]'
```

### Developer Alerts Prefix
This is the prefix of what will be shown when a check set as experimental will flag. This is only shown when the developer alerts are turned on using a command like `/kauri alerts dev`.

#### Example
```
alerts:
  devPrefix: '&8[&c&lDEV&8]'
```

### Alert Message
Here you can configure the alert message styling. You can change the language, format, and colors if you'd really like.

#### Example
```
alerts:
  alertMessage: '%prefix% &f%player% &7failed &f%check% &8(&7vl=&f%vl%&7, &7chance=&f%chance%&8)'
```

### Alerts Delay
Calculated in milliseconds, this is the delay between different alerts. This is calculated per player, and per check. For example, this allows a staff member to be able to see all the checks any player would be flagging, but without spamming the chat nearly as bad as it normally would.

#### Example
```
alerts:
  alertsDelay: 1000
```

### TestMode
Turning this on will players the alerts of the checks they flag to themselves. This is overridden when a the player has the permission to have alerts enabled, and has alerts enabled, therefore sending alerts of all players who flag like normal. This is useful for anticheat test servers.

#### Example
```
alerts:
  testMode: false
```

### Print To Console
This will print the alerts to console like it would to players ingame with alerts enabled. However, with the caveat that there is no color formatting to make it more readable. This is useful for monitoring a server through a console terminal.

#### Example
```
alerts:
  printToConsole: false
```

### Enable On Join
When the field is set to true, this will enable alerts by default for anyone with the `kauri.alerts` permission when they join the server.

#### Example
```
alerts:
  enableOnJoin: true
```

### Show Experimental Alerts
This will show alerts without having developer alerts enabled. This generally isn't recommended, especially for larger servers.

#### Example
```
alerts:
  showExperimentalAlerts: false
```

### Tps Threshold
If the TPS drops below this threshold, then alerts will not send and any flags will not count towards any player's ban violation. This is recommended to not drop any lower than it is currently at. However, if you notice any issues with false positives and TPS drops, you can increase this until you find there is no longer an issue.

#### Example
```
alerts:
  tpsThreshold: 14.0
```

***

# Executable Broadcast
This is an option to broadcast a player being banned by Kauri. This is good for networks who want to scare players from cheating since you now have the best anticheat out there.


***

### Enabled
This is where you can toggle this feature on or off.

#### Example
```
executable:
  broadcast:
    enabled: false
```

### Message
This is where you can configure the message that is broadcasted.

#### Example
```
executable:
  broadcast:
    message: |-
      &8--------------------------------
      &6&lKauri &7has removed &e%player% from the server for cheating.
      &8--------------------------------
```

***

# Bypass
You can configure your own bypass permission, and whether or not you want one to exist.

***

### Enabled
Here you can toggle this permission's functionality on or off.

#### Example
```
bypass:
  enabled: true
```

### Permission
Change the permission to what you would like if you so wish.

#### Example
```
bypass:
  permission: kauri.bypass
```

***

# AntiVPN
This is one of the value-added features Kauri contains. By default, you get automatic corporate IP detection for **free**. This blocks pretty much all paid VPNs, except for VPNs using residential proxies. 

***

## License

### Code
Here you can put the AntiVPN license code you purchased on https://funkemunky.cc/shop. This provides extra proxy detection using machine learning. It even detects IPs used in massive bot attacks, including advanced DDOS attacks.

#### Example
```
antivpn:
  license:
    code: ''
```

### Override
This will override your Kauri license found in the KauriLoader config. You will need to set this to true when putting in your purchased license.

#### Example
```
antivpn:
  license:
    override: false
```

***

## Privacy Mode
The Kauri AntiVPN Analyzer can show IPs, Locations, and other personal information you might not want people finding on your players. This is in place for large networks who care about their player's security. This way you can still find is someone is using a VPN without sharing personal information, if you have the AntiPUP system for AntiVPN detection disabled.

### Enabled
This is where you can toggle the Privacy Mode feature.

#### Example
```
antivpn:
  privacyMode:
    enabled: false
```

### Override Permission Toggle
This is where you can toggle an override permission to override the privacy protection. This is so if you have staff members you can trust, you can apply this permission to override the privacy protection and show the sensitive information anyway.

#### Example
```
antivpn:
  privacyMode:
    overrideForPermission: false
```

### Override Permission
This is where you can change the override permission if you want. Since the default one is a little bit hard to type over and over again if you're setting it for multiple groups, this is a useful feature.

#### Example
```
antivpn:
  privacyMode:
    overridePermission: kauri.antivpn.privacyOverride
```

***

# Data
This is where you can configure how data generated for Kauri is stored, including for each individual feature.


***

## Stats
You can configure how statistics are saved. These statistics include how many players were banned, and how many alerts were sent.

### Storage Type
You can configure the storage type to `MONGO`, `MYSQL`, or `FLATFIE`.

#### Example
```
data:
  stats:
    type: FLATFILE
```

***

## Logging
This is where all checks players are stored.

### Storage Type
You can configure the storage type to `MONGO`, `MYSQL`, or `FLATFIE`.

#### Example
```
data:
  logging:
    type: FLATFILE
```

### Remove Ban Information On Join
If this option is set to true, when a player who reached an executable threshold was removed but joins back, then the ban count will be deducted by one.

#### Example
```
data:
  logging:
    removeBanInfoOnJoin: true
```
***

# BanWave
This is a feature that allows automatic banning off many cheaters at once. Instead of instantly banning when detected, you can mask the reason the cheater got banned by banning just a little bit later.

***
### Toggle
This is where you can toggle automatic banwaves on or off.

#### Example
```
banwave:
  enabled: false
```

***
### Broadcast
You can broadcast the bans of each player in the chat with your own customizable message. This is the field where you can toggle it off or on.

#### Example
```
banwave:
  broadcast: false
```

***
### Message Administrators
This is a field where it will message people with the permission to start banwaves key information that would normally only be printed to console.

#### Example
```
banwave:
  messageAdmins: true
```

***
### Ban Instantly
This is where you can choose to have a delay in between player bans or have everyone who is queued in the banwave just to be banned instantly. A delay is usually nice for fun server events.

#### Example
banwave:
  banInstantly: true
```

***
### Punishment Command
This is the command that will be run on the players queued for the banwave.

#### Example
banwave:
  punishCommand: ban %player% [Kauri] Judgement Day

***