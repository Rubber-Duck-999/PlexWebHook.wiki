# Welcome to the HouseGuard-NetworkAccessController wiki!


## Behaviour

This is essentially the gatekeeper of the external interfaces to the System.
Communicates with system and External System Controller. Passes on data and image requests. Manages secure communication. Manages Firewall for target. Checks whether devices are on the network.

## Requirements

1. The component must shutdown the network if an unexpected traffic appears above 100kb/s download.
1. Every Hour the NAC must scan the current network to find devices, every device found must be published in a Device Request. If a Device Response is received then it must be checked against devices found and publish a Device Found with New or Blocked devices.
1. If a authentication request is received then the mac address must be checked against authorised devices.
1. If a status update has been received then it must publish in a data info topic if a connection is setup. Elsewise it must publish a status message topic with all of the sent data on the hour only.
1. The component must ensure no ssh sessions are running from outside the network.
1. The component must block all incoming traffic on all known ports unless allowed by EVM connection.
1. If a device add is received, NAC must publish a Device Update with the details for a new device to be created.
1. NAC must create a random GUID daily for ESC to use on requests and must publish in GUID Update.

## Interface

| Subscribe Topics             | Publish Topics                |
|------------------------------|:-----------------------------:|
| Device Response              | Failure (Network)             |
| Request Data (TLS)           | Event NAC                     |
| Authentication Request (TLS) | Request Database              |
| Data Info                    | Data Response (TLS)           |
| Device Add (TLS)             | Device Found                  |
|                              | Authentication Response (TLS) |
|                              | Unauthorised Connection       |
|                              | Device Request                |
|                              | Device Update                 |  
|                              | Status (NAC)                  |
|                              | GUID.Update                   |

## Event NAC

* Nmap error
* Blocked Device
* Unknown Device

## Status NAC

* Devices active
* Blocked devices
* Unknown devices
* Allowed Devices
* Last time ESC connected    
