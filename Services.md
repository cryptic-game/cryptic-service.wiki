# Hydra

Hydra is an Bruteforce tool for hacking services which are exposed and allow remote access e.g. Telnet , SSH
This Tool have to be called twice first one starts the bruteforce process the next stops it and returns the result.

***input:***

        {"device_uuid":"9429667a-28c6-4cba-ae18-5652ecfa2348",
         "service_uuid:"6988c51b-194e-49cc-ae27-33f41767bc18" ,
         "target_device:" 910f2c97-c7d0-4dbe-9c81-14588113e9fb",
         "target_service:"9df869e4-99ad-46ce-93ec-adaa34258b9b"}
        
***returns:***

First call:

       {"ok":True}

Second call:

       {'ok': True, 'access': False, 'time': 1.3643243312835693}

This Bruteforce attack was not successful. 


# nmap
 
Nmap is an portscanner it provides you with a list of services running on varius ports on an given device.

***input:***

        {"device_uuid":"9429667a-28c6-4cba-ae18-5652ecfa2348",
         "service_uuid:"6988c51b-194e-49cc-ae27-33f41767bc18" ,
         "target_device:" 910f2c97-c7d0-4dbe-9c81-14588113e9fb"}
        
***returns:***
    
        {"services":
                     [
                     {'uuid': '578d128e-c250-4f01-a9f5-8a206a2e83d8', 'name': 'Telnet', 'running_port': 23, 'device': 'a0c71aa1-938e-4a6b-bdfb-1159d7f49331'}
                     ]
        }