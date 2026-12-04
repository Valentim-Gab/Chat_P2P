<div align="center">

# Chat P2P (SoChat)

Português | [English](README.en.md)

Chat peer-to-peer para rede local em **Java Swing**, com descoberta de usuários por **broadcast UDP**, status de presença e conversas privadas por **TCP** em abas.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-5382A1?style=for-the-badge&logoColor=white)
![UDP + TCP](https://img.shields.io/badge/UDP_%2B_TCP-4A4A4A?style=for-the-badge&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

## Sobre o projeto

Trabalho da disciplina de Redes de Computadores da UFSM, feito em dupla. Não existe servidor central: cada instância anuncia a si mesma na rede, monta a lista de quem está online e abre conexões diretas para conversar.

Há um vídeo de apresentação do projeto: [youtu.be/8XazTfLq-Bs](https://youtu.be/8XazTfLq-Bs).

## Funcionalidades

- Nome de usuário escolhido ao abrir o programa.
- Status de presença: Disponível, Não perturbe e Volto logo, cada um com sua cor.
- Lista de usuários online atualizada automaticamente; quem para de responder por mais de 30 segundos sai da lista.
- Conversas privadas em abas, que podem ser fechadas individualmente.

## Como funciona

```mermaid
flowchart LR
    subgraph A["Instância A"]
        SP["SendProbe<br/>a cada 5 s"]
        RP["ReceiveProbe<br/>UDP :8080"]
        UL["UpdateList<br/>a cada 8 s"]
        SV["Server<br/>TCP :8081"]
    end
    SP -- "probe JSON (nome, status)<br/>broadcast UDP :8080" --> Rede(("Rede local"))
    Rede --> RP
    RP --> Lista["Lista de usuários"]
    UL -- "remove quem passou de 30 s" --> Lista
    Lista -- "abre conversa" --> Cliente["Client<br/>TCP"] -- "Message JSON" --> SVB["Server de outra instância :8081"]
```

- **Probes (UDP)**: a thread `SendProbe` envia a cada 5 segundos um JSON com nome e status para o endereço de broadcast. A `ReceiveProbe` escuta a porta 8080, ignora os próprios pacotes e registra o horário do último probe de cada usuário.
- **Limpeza da lista**: a thread `UpdateList` roda a cada 8 segundos e remove, com acesso sincronizado, os usuários sem probe há mais de 30 segundos.
- **Mensagens (TCP)**: cada instância mantém um `ServerSocket` na porta 8081. As mensagens são objetos `Message` serializados em JSON com Jackson e entregues na aba de conversa correspondente.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Java + Swing | Interface com lista de usuários, `JTabbedPane` para conversas e seletor de status |
| `DatagramSocket` (UDP) | Broadcast de presença e descoberta do endereço local de saída |
| `ServerSocket` / `Socket` (TCP) | Entrega das mensagens ponto a ponto |
| Threads e `synchronized` | Envio, recepção e limpeza da lista rodando em paralelo com segurança |
| Jackson | Serialização de probes e mensagens em JSON |
| Lombok | Models e enum de status com menos código repetitivo |
| Maven | Build e geração do `sochat.jar` |

## Estrutura do projeto

```
sochat/src/main/java/br/ufsm/csi/redes/
├── App.java
├── enums/        # UserStatus
├── models/       # User, Probe, Message
├── services/     # ProbeService, RecipientService
├── thread/       # SendProbe, ReceiveProbe, UpdateList
├── server/       # Server (TCP) e Client
└── views/        # ChatClientSwing
```

## Como executar

Use o JAR pronto na raiz:

```bash
java -jar sochat.jar
```

Ou compile com Maven a partir de `sochat/`. Rode em duas ou mais máquinas da mesma rede e libere as portas UDP 8080 e TCP 8081.

## Autores

- **Gabriel Valentim Xavier de Arruda**
- **Eduardo Londero Vieira**

Gabriel Valentim, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
