# Welcome to the HouseGuard-NetworkAccessController wiki!


## Behaviour

This is essentially the gatekeeper of the external interfaces to the System.
Communicates with system and External System Controller. Passes on data and image requests. Manages secure communication. Manages Firewall for target. Checks whether devices are on the network.

## Requirements

1. The component must shutdown the network if an unexpected traffic appears.
1. Must check whether on the network currently the expected mac addresses of the user's mobile phones are connected, if so it must publish a Topic with time found of the phone found, Device Found.
1. If a authentication request is received then the ip address must be translated to whether its the same device communicating. 
1. If a status update has been received then it must publish in a data info topic if a connection is setup.
1. If a Request Access is recieved the pin must be checked against the current pin set and if correct or incorrect return a PASS or FAIL in Access Response.


## Interface

| Subscribe Topics       | Publish Topics          |
| -----------------------|:-----------------------:|
| Request Image          | Failure (Network)       |
| Request Data           | Event NAC               |
| Authentication Request | Request Database        |
| Data Info              | Data Response           |
| Status Update          | Device Found            |
|                        | Authentication Response |
| Request Access         | Access Response         |
