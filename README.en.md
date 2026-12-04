<div align="center">

# Chat P2P (SoChat)

[Português](README.md) | English

A peer-to-peer local network chat in **Java Swing**, with user discovery through **UDP broadcast**, presence status and private conversations over **TCP** in tabs.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-5382A1?style=for-the-badge&logoColor=white)
![UDP + TCP](https://img.shields.io/badge/UDP_%2B_TCP-4A4A4A?style=for-the-badge&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

## About

A pair project for the Computer Networks course at UFSM. There is no central server: each instance announces itself on the network, builds the list of who is online and opens direct connections to chat.

There is a presentation video of the project: [youtu.be/8XazTfLq-Bs](https://youtu.be/8XazTfLq-Bs).

## Features

- Username chosen when the program starts.
- Presence status: Available, Do not disturb and Be right back, each with its own color.
- Online user list updated automatically; anyone silent for more than 30 seconds leaves the list.
- Private conversations in tabs that can be closed one by one.

## How it works

```mermaid
flowchart LR
    subgraph A["Instance A"]
        SP["SendProbe<br/>every 5 s"]
        RP["ReceiveProbe<br/>UDP :8080"]
        UL["UpdateList<br/>every 8 s"]
        SV["Server<br/>TCP :8081"]
    end
    SP -- "JSON probe (name, status)<br/>UDP broadcast :8080" --> Net(("Local network"))
    Net --> RP
    RP --> List["User list"]
    UL -- "removes anyone past 30 s" --> List
    List -- "opens a chat" --> Client["Client<br/>TCP"] -- "JSON Message" --> SVB["Another instance's Server :8081"]
```

- **Probes (UDP)**: the `SendProbe` thread sends a JSON with name and status to the broadcast address every 5 seconds. `ReceiveProbe` listens on port 8080, ignores its own packets and records each user's last probe time.
- **List cleanup**: the `UpdateList` thread runs every 8 seconds and, with synchronized access, removes users with no probe for more than 30 seconds.
- **Messages (TCP)**: each instance keeps a `ServerSocket` on port 8081. Messages are `Message` objects serialized to JSON with Jackson and delivered to the matching chat tab.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Java + Swing | UI with a user list, `JTabbedPane` for conversations and a status picker |
| `DatagramSocket` (UDP) | Presence broadcast and finding the outbound local address |
| `ServerSocket` / `Socket` (TCP) | Point-to-point message delivery |
| Threads and `synchronized` | Sending, receiving and list cleanup running safely in parallel |
| Jackson | Serializing probes and messages to JSON |
| Lombok | Models and the status enum with less boilerplate |
| Maven | Build and generating `sochat.jar` |

## Project structure

```
sochat/src/main/java/br/ufsm/csi/redes/
├── App.java
├── enums/        # UserStatus
├── models/       # User, Probe, Message
├── services/     # ProbeService, RecipientService
├── thread/       # SendProbe, ReceiveProbe, UpdateList
├── server/       # Server (TCP) and Client
└── views/        # ChatClientSwing
```

## Getting started

Use the ready-made JAR at the root:

```bash
java -jar sochat.jar
```

Or build with Maven from `sochat/`. Run it on two or more machines on the same network and allow UDP port 8080 and TCP port 8081.

## Authors

- **Gabriel Valentim Xavier de Arruda**
- **Eduardo Londero Vieira**

Gabriel Valentim, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
