# Welcome to the HouseGuard-NetworkAccessController wiki!


## Behaviour

This is essentially the gatekeeper of the external interfaces to the System.
Hands out command to power status of the components, communicates with system UI and External System Controller. Passes on data and image requests. Manages secure communication. Manages Firewall for target

## Requirements

1. The component must shutdown the network if an unexpected traffic appears.
1. Upon installation the component must intake an admin password and store it securely. If an access request topic is received it must determine whether the contents match the admin password. If it doesn’t it must publish an access response topic with a TRUE result. If it is successful it must publish an access response topic with FALSE result.
1. If access granted is published the node may receive monitor update topic, if the topic has set monitor mode to ON/OFF then the component must enter monitor mode ON/OFF and publish monitor state topic.
1. The rules for which allowed senders to the network will be specified below in ip rules.


## Interface

| Subscribe Topics       | Publish Topics          |
| -----------------------|:-----------------------:|
| Request Image          | Failure (Network)       |
| Request Data           | Event NAC               |
| Authentication Request | Request Database        |
| Data Info              | Data Response           |
|                        | Access Response         |
|                        | Failure (Component)     |
|                        | Weather                 |
|                        | Authentication Response |
