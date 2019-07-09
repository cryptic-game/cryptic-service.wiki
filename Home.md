# cryptic-service
#### Python Microservice for the community project Cryptic

### *Service*
#### Explanation of dict keys:
1. **user_uuid** is the unique identifier for a user account in the game.
2. **device_uuid** is the unique identifier for a device in the game.
3. **service_uuid** is the unique identifier for a service in the game.
4. **name** is the name of the service (*ssh*, *telnet*, *portscan*, *bruteforce* or *miner*).
5. **target_device** is the device_uuid of the target device.
6. **wallet_uuid** is the source_uuid of the wallet to connect to the miner.

#### User Endpoints:
* Endpoint **['create']** is to create a new service:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "name": "ssh"
        }

    ***Returns:***

        {
            "owner": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
            "running": true,
            "running_port": 22,
            "name": "ssh",
            "consumption": 100,
            "uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01",
            "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "part_owner": null
        }

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "name": "miner",
            "wallet_uuid": "f2fee0ff-5edc-4725-9f63-62838527375e"
        }

    ***Returns:***

        {
            "owner": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
            "running": false,
            "running_port": null,
            "name": "miner",
            "consumption": 5000,
            "uuid": "71f7c673-514d-4123-b784-c05150fdfa92",
            "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "part_owner": null
        }

    ***Errors:***

        {"error": "service_not_supported"}
        {"error": "device_not_found"}
        {"error": "permission_denied"}
        {"error": "already_own_this_service"}
        {"error": "wallet_not_found"}

* Endpoint **['list']** is to get a list of all services on a specific device:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea"
        }

    ***Returns:***

        {
            "services": [
                {
                    "owner": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
                    "running": true,
                    "running_port": 22,
                    "name": "ssh",
                    "consumption": 100,
                    "uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01",
                    "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
                    "part_owner": null
                },
                {
                    "owner": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
                    "running": false,
                    "running_port": null,
                    "name": "miner",
                    "consumption": 5000,
                    "uuid": "71f7c673-514d-4123-b784-c05150fdfa92",
                    "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
                    "part_owner": null
                }
            ]
        }

    ***Errors:***

        {"error": "permission_denied"}

* Endpoint **['public_info']** is to get public information about a specific service:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01"
        }

    ***Returns:***

        {
            "running_port": 22,
            "name": "ssh",
            "uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01",
            "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea"
        }

    ***Errors:***

        {"error": "unknown_service"}

* Endpoint **['private_info']** is to get private information about a specific service:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01"
        }

    ***Returns:***

        {
            "owner": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
            "running": true,
            "running_port": 22,
            "name": "ssh",
            "consumption": 100,
            "uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01",
            "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "part_owner": null
        }

    ***Errors:***

        {"error": "unknown_service"}
        {"error": "permission_denied"}

* Endpoint **['turn_off_on']** is to turn a service on/off:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01"
        }

    ***Returns:***

        {
            "owner": "c9456d2e-75a2-46ea-ade5-1d62739846a2",
            "running": false,
            "running_port": 22,
            "name": "ssh",
            "consumption": 100,
            "uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01",
            "device": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "part_owner": null
        }

    ***Errors:***

        {"error": "service_not_found"}
        {"error": "permission_denied"}

* Endpoint **['use']** is to use a specific service (in this example the portscan service):

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "863c2f9d-b39c-4624-8633-ae94e6635189",
            "target_device": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa"
        }

    ***Returns:***

        {
            "services": [
                {
                    "running_port": 22,
                    "name": "ssh",
                    "uuid": "db72fc1f-1417-4fbb-b482-15931c5fef3b",
                    "device": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa"
                },
                {
                    "running_port": 23,
                    "name": "telnet",
                    "uuid": "beeee787-fc25-420f-8149-69ae63782b71",
                    "device": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa"
                }
            ]
        }

    ***Errors:***

        {"error": "unknown_service"}
        {"error": "service_cannot_be_used"}

* Endpoint **['part_owner']** is to check if the user hacked a specific device and has access to it:

    ***Input:***

        {
            "device_uuid": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa"
        }

    ***Returns:***

        {
            "ok": false
        }


* Endpoint **['delete']** is to delete a service:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "dd25984e-9f5b-4a36-aaab-9c3ad7ae6f01"
        }

    ***Returns:***

        {
            "ok": true
        }

    ***Errors:***

        {"error": "service_not_found"}
        {"error": "permission_denied"}

#### Microservice Endpoints:
* Endpoint **['check_part_owner']** is to check if the user hacked a device and has access to it:

    ***Input:***

        {
            "device_uuid": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa",
            "user_uuid": "c9456d2e-75a2-46ea-ade5-1d62739846a2"
        }

    ***Returns:***

        {
            "ok": false
        }


### *Bruteforce*
#### Explanation of dict keys:
1. **user_uuid** is the unique identifier for a user account in the game.
2. **device_uuid** is the unique identifier for a device in the game.
3. **service_uuid** is the unique identifier for the bruteforce service.
4. **target_device** is the device_uuid of the target device.
5. **target_service** is the service_uuid of the target service.

#### User Endpoints:
* Endpoint **['bruteforce', 'attack']** is to start a bruteforce attack:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "bdb4f761-2b99-4cc7-8499-4462f1bf2c23",
            "target_device": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa",
            "target_service": "db72fc1f-1417-4fbb-b482-15931c5fef3b"
        }

    ***Returns:***

        {
            "ok": true
        }

    ***Errors:***

        {"error": "service_not_found"}
        {"error": "service_not_running"}

* Endpoint **['bruteforce', 'status']** is to get information about a running attack:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "bdb4f761-2b99-4cc7-8499-4462f1bf2c23"
        }

    ***Returns:***

        {
            "target_device": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa",
            "target_service": "db72fc1f-1417-4fbb-b482-15931c5fef3b",
            "started": 1562687627,
            "pen_time": 551.504157781601,
            "uuid": "bdb4f761-2b99-4cc7-8499-4462f1bf2c23"
        }

    ***Errors:***

        {"error": "service_not_found"}
        {"error": "attack_not_running"}

* Endpoint **['bruteforce', 'stop']** is to stop a running bruteforce attack:

    ***Input:***

        {
            "device_uuid": "3430b8d8-5934-4f3d-9d64-8837e8e50dea",
            "service_uuid": "bdb4f761-2b99-4cc7-8499-4462f1bf2c23"
        }

    ***Returns:***

        {
            "target_device": "dc89181f-8571-45f0-9f3d-2cc4bbe8c3fa",
            "access": true,
            "time": 598.8692226409912,
            "ok": true
        }

    ***Errors:***

        {"error": "service_not_found"}
        {"error": "attack_not_running"}

### *Miner*
#### Explanation of dict keys:
1. **user_uuid** is the unique identifier for a user account in the game.
2. **service_uuid** is the unique identifier for the miner service.
3. **wallet_uuid** is the unique identifier for the wallet the miner is connected to.
4. **power** is the amount of power of the miner (between 0% and 100%). Miner stops at power < 10%

#### User Endpoints:
* Endpoint **['miner', 'list']** is to get a list of all miners connected to a specific wallet:

    ***Input:***

        {
            "wallet_uuid": "f2fee0ff-5edc-4725-9f63-62838527375e"
        }

    ***Returns:***

        {
            "miners": [
                {
                    "wallet": "f2fee0ff-5edc-4725-9f63-62838527375e",
                    "started": null,
                    "power": 0,
                    "uuid": "71f7c673-514d-4123-b784-c05150fdfa92"
                }
            ]
        }


* Endpoint **['miner', 'get']** is to get information about a miner:

    ***Input:***

        {
            "service_uuid": "71f7c673-514d-4123-b784-c05150fdfa92"
        }

    ***Returns:***

        {
            "wallet": "f2fee0ff-5edc-4725-9f63-62838527375e",
            "started": null,
            "power": 0,
            "uuid": "71f7c673-514d-4123-b784-c05150fdfa92"
        }

    ***Errors:***

        {"error": "miner_not_found"}

* Endpoint **['miner', 'wallet']** is to connect the miner to a different wallet:

    ***Input:***

        {
            "service_uuid": "71f7c673-514d-4123-b784-c05150fdfa92",
            "wallet_uuid": "9c9fe019-6486-4a17-97e3-4a52bba85f0c"
        }

    ***Returns:***

        {
            "wallet": "9c9fe019-6486-4a17-97e3-4a52bba85f0c",
            "started": null,
            "power": 0,
            "uuid": "71f7c673-514d-4123-b784-c05150fdfa92"
        }

    ***Errors:***

        {"error": "miner_not_found"}
        {"error": "device_not_found"}
        {"error": "permission_denied"}
        {"error": "wallet_not_found"}

* Endpoint **['miner', 'power']** is to set the power of the miner:

    ***Input:***

        {
            "service_uuid": "71f7c673-514d-4123-b784-c05150fdfa92",
            "power": 100
        }

    ***Returns:***

        {
            "wallet": "f2fee0ff-5edc-4725-9f63-62838527375e",
            "started": 1562692500,
            "power": 100,
            "uuid": "71f7c673-514d-4123-b784-c05150fdfa92"
        }

    ***Errors:***

        {"error": "miner_not_found"}
        {"error": "device_not_found"}
        {"error": "permission_denied"}

#### Microservice Endpoints:
* Endpoint **['miner', 'collect']** is to collect all the coins that have been mined for a specific wallet:

    ***Input:***

        {
            "wallet_uuid": "f2fee0ff-5edc-4725-9f63-62838527375e"
        }

    ***Returns:***

        {
            "coins": 42
        }