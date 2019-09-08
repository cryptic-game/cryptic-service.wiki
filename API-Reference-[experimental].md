# Services

## /public_info
### Returns public information about a service
Required parameters:
- `device_uuid`: The device the service is running on
- `service_uuid`: The UUID of the service

Responses:
- Success:
```json
{
  "uuid": "<UUID of the service>",
  "name": "<Name of the service>", 
  "running_port": "<Port the service runs on [number]>",
  "device": "<UUID of the device the service runs on>"
}
```
- Service not found:
```json
{"error": "unknown_service"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```


## /use
### Uses a simple service (currently `portscan`)
Required parameters:
- `device_uuid`: The UUID of the device the service runs on
- `service_uuid`: The UUID of the service which should be used

Parameters for the `portscan` service:
- `target_device`: The device to run the port-scan on

Responses:
- Success (`portscan` service):
```json
{
  "services": [{
    "uuid": "<UUID of the service>",
    "name": "<Name of the service>", 
    "running_port": "<Port the service runs on [number]>",
    "device": "<UUID of the device the service runs on>"
  }]
}
```
- Service not found or no permission:
```json
{"error": "unknown_service"}
```
- That service cannot be used:
```json
{"error": "service_cannot_be_used"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_request"}
```

## /private_info
### Returns private information about a service
Required parameters:
- `device_uuid`: The device the service is running on
- `service_uuid`: The UUID of the service

Responses:
- Success:
```json
{
  "uuid": "<UUID of the service>",
  "device": "<UUID of the device the service runs on>",
  "owner": "<UUID of the owner of the service>",
  "name": "<Name of the service>",
  "running": "<Whether the service is currently running [boolean]>",
  "running_port": "<Port the service runs on [number]>",
  "part_owner": "<UUID of the user who has hacked the service>",
  "speed": "<Speed of the service [number]>"
}
```
- Service not found:
```json
{"error": "unknown_service"}
```
- No permission to get private information about the service
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /toggle
### Toggles a service between on and off
Required parameters:
- `device_uuid`: The device the service is running on
- `service_uuid`: The UUID of the service

Responses:
- Success:
```json
{
  "uuid": "<UUID of the service>",
  "device": "<UUID of the device the service runs on>",
  "owner": "<UUID of the owner of the service>",
  "name": "<Name of the service>",
  "running": "<Whether the service is currently running [boolean]>",
  "running_port": "<Port the service runs on [number]>",
  "part_owner": "<UUID of the user who has hacked the service>",
  "speed": "<Speed of the service [number]>"
}
```
- Service not found:
```json
{"error": "service_not_found"}
```
- No permission to toggle the service:
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /delete
### Deletes an existing service
Required parameters:
- `device_uuid`: The device the service is running on
- `service_uuid`: The UUID of the service

Responses:
- Success:
```json
{"ok": true}
```
- Service not found:
```json
{"error": "service_not_found"}
```
- No permission to delete the service:
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /list
### Returns a list of the services on a device
Required parameters:
- `device_uuid`: The UUID of the device 

Responses:
- Success:
```json
{
  "services": [{
    "uuid": "<UUID of the service>",
    "device": "<UUID of the device the service runs on>",
    "owner": "<UUID of the owner of the service>",
    "name": "<Name of the service>",
    "running": "<Whether the service is currently running [boolean]>",
    "running_port": "<Port the service runs on [number]>",
    "part_owner": "<UUID of the user who has hacked the service>",
    "speed": "<Speed of the service [number]>"
  }]
}
```
- No permission to get a list of the services:
```json
{"error": "permission_denied"}
```
- The device does not exist:
```json
{"error": "device_not_found"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /create
### Installs a new service on a device
Required parameters:
- `device_uuid`: The UUID of the device the service should be created on
- `name`: The name of the service (one of `ssh`, `telnet`, `portscan`, `bruteforce` or `miner`)

Parameters if `name` is `miner`:
- `wallet_uuid`: The UUID of the wallet the generated coins from the miner should be transferred to

Responses:
- Success:
```json
{
  "uuid": "<UUID of the service>",
  "device": "<UUID of the device the service runs on>",
  "owner": "<UUID of the owner of the service>",
  "name": "<Name of the service>",
  "running": "<Whether the service is currently running [boolean]>",
  "running_port": "<Port the service runs on [number]>",
  "part_owner": "<UUID of the user who has hacked the service>",
  "speed": "<Speed of the service [number]>"
}
```
- The device does not exist:
```json
{"error": "device_not_found"}
```
- The specified service in `name` does not exist:
```json
{"error": "service_not_supported"}
```
- The same service already is on the device
```json
{"error": "already_own_this_service"}
```
- The wallet for the miner does not exist:
```json
{"error": "wallet_not_found"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_request"}
```

## /part_owner
### Returns whether you have hacked a device and have access to it
Required parameters:
- `device_uuid`: The UUID of the device

Responses:
- You have access:
```json
{"ok": true}
```
- You have not hacked the device:
```json
{"ok": false}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /check_part_owner _[MS]_
### Returns whether a user has hacked a device and has access to it
Required parameters:
- `device_uuid`: The UUID of the device
- `user_uuid` The UUID of the user

Responses:
- You have access:
```json
{"ok": true}
```
- You have not hacked the device:
```json
{"ok": false}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /hardware/scale _[MS]_
###
Required parameters:
- `service_uuid`: The UUID of the service
- `cpu`
- `ram`
- `gpu`
- `disk`
- `network`

Responses:
- Success:
```json
{"ok": true}
```

## /hardware/stop _[MS]_
### Stops all services on a device
Required parameters:
- `device_uuid`: The UUID of the device

Responses:
- Success:
```json
{"ok": true}
```

## /hardware/delete _[MS]_
### Deletes all services on a device
Required parameters:
- `device_uuid`: The UUID of the device

Responses:
- Success:
```json
{"ok": true}
```

# Bruteforce Service

## /bruteforce/attack
### Starts a bruteforce attack against a service
Required parameters:
- `device_uuid`: The UUID of the device the service which is used to start the attack is on
- `service_uuid`: The UUID of the bruteforce service which is used to start the attack
- `target_device`: The UUID of the target device
- `target_service`: The UUID of the service to attack

Responses:
- Success:
```json
{"ok": true}
```
- The bruteforce or target service was not found:
```json
{"error": "service_not_found"}
```
- The target service is not running:
```json
{"error": "service_not_running"}
```
- The bruteforce service is already running an attack:
```json
{"error": "attack_already_running"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /bruteforce/status
### Returns the progress of a bruteforce attack
Required parameters:
- `device_uuid`: The UUID of the device the bruteforce service runs on
- `service_uuid`: The UUID of the bruteforce service

Responses:
- Success:
```json
{
  "uuid": "<The UUID of the bruteforce service>",
  "started": "<Timestamp of the begin of the bruteforce attack or of the last time the /bruteforce/status endpoint was called [number]",
  "target_service": "<The UUID of the service the bruteforce service is currently attacking>",
  "target_device": "<The UUID of the device the target service is running on>",
  "progress": "<The progress of the bruteforce attack [number]>"
}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /bruteforce/stop
### Stops a running bruteforce attack
Required parameters:
- `device_uuid`: The UUID of the device the bruteforce service runs on
- `service_uuid`: The UUID of the bruteforce service

Responses:
- Success:
```json
{
  "ok": true, 
  "access": "<Whether the attack was successful and you now have access to the device [boolean]>", 
  "progress": "<The progress of the bruteforce attack [number]", 
  "target_device": "<The target device you now have access to if the attack was successful>"
}
```
- The bruteforce service was not found or the bruteforce target service does not exist anymore:
```json
{"error": "service_not_found"}
```
- The bruteforce service is not currently running an attack:
```json
{"error": "attack_not_running"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

# Crypto-Miner Service

## /miner/get
### Returns properties of a miner service
Required parameters:
- `service_uuid`: The UUID of the miner service

Responses:
- Success:
```json
{
  "uuid": "<The UUID of the miner service>",
  "wallet": "<The wallet the miner currently transfers its generated morphcoins to>",
  "started": "<The timestamp of the start or the last coin transfer [number]>",
  "power": "<The current power allocated to the miner 0-1 [number]>"
}
```
- The miner service was not found:
```json
{"error": "miner_not_found"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /miner/list
### Returns a list of miners which are connected to a wallet
Required parameters:
- `wallet_uuid`: The UUID of the wallet

Responses:
- Success:
```json
{
  "miners": [{
    "uuid": "<The UUID of the miner service>",
    "wallet": "<The wallet the miner currently transfers its generated morphcoins to>",
    "started": "<The timestamp of the start or the last coin transfer [number]>",
    "power": "<The current computing power allocated to the miner 0-1 [number]>"
  }]
}
```

## /miner/wallet
### Connects the miner to another wallet
Required parameters:
- `service_uuid`: The UUID of the miner service
- `wallet_uuid`: The UUID of the wallet to connect to the miner

Responses:
- Success:
```json
{
  "uuid": "<The UUID of the miner service>",
  "wallet": "<The wallet the miner currently transfers its generated morphcoins to>",
  "started": "<The timestamp of the start or the last coin transfer [number]>",
  "power": "<The current computing power allocated to the miner 0-1 [number]>"
}
```
- The miner service was not found:
```json
{"error": "miner_not_found"}
```
- The device the miner was running on does not exist anymore:
```json
{"error": "device_not_found"}
```
- No permission to change the wallet:
```json
{"error": "permission_denied"}
```
- A wallet with the UUID `wallet_uuid` was not found:
```json
{"error": "wallet_not_found"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /miner/power
### Changes the computing power allocated to a miner
Required parameters:
- `service_uuid`: The UUID of the miner service
- `power`: The new computing power (0-1)

Responses:
- Success:
```json
{
  "uuid": "<The UUID of the miner service>",
  "wallet": "<The wallet the miner currently transfers its generated morphcoins to>",
  "started": "<The timestamp of the start or the last coin transfer [number]>",
  "power": "<The current computing power allocated to the miner 0-1 [number]>"
}
```
- The miner service was not found:
```json
{"error": "miner_not_found"}
```
- The device the miner was running on does not exist anymore:
```json
{"error": "device_not_found"}
```
- No permission to change the computing power:
```json
{"error": "permission_denied"}
```
- Missing or invalid parameters:
```json
{"error": "invalid_input_data"}
```

## /miner/collect _[MS]_
### Returns all newly mined morphcoins from all miners which are connected to a given wallet
Required parameters:
- `wallet_uuid`: The UUID of the wallet

Responses:
- Success:
```json
{
  "coins": "<Sum of all newly mined morphcoins for the given wallet [number]>"
}
```
