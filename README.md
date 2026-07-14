# Estudo de Caso — Gestão de Limites e Autorização em Canais Digitais

## Visão geral

Este repositório reúne a proposta arquitetural elaborada para o estudo de caso de **Gestão de Limites e Autorização em Canais Digitais**.

O objetivo da solução é permitir que clientes consultem e ajustem o limite de seus cartões por diferentes canais, garantindo que o novo valor seja considerado rapidamente nas decisões relacionadas à disponibilidade de limite, mesmo quando houver indisponibilidade ou degradação do sistema legado.

A proposta foi construída com foco em:

- aderência ao escopo do estudo de caso;
- viabilidade técnica;
- disponibilidade;
- escalabilidade;
- consistência do limite;
- integração segura com o legado;
- simplicidade operacional;
- decisões arquiteturais defensáveis.

> **Importante:** a solução não propõe substituir todo o sistema legado. O escopo está limitado ao domínio de gestão operacional de limites e à decisão de disponibilidade de limite para autorização. As demais capacidades do ecossistema de cartões permanecem nos sistemas existentes.

---

# Problema

O cenário apresentado possui os seguintes desafios principais:

- consulta e ajuste de limite por aplicativo, web e central de atendimento;
- necessidade de refletir rapidamente o novo limite;
- autorização baseada no limite mais atualizado possível;
- sistema legado com interface síncrona;
- latência média de aproximadamente 800 milissegundos;
- disponibilidade limitada fora do horário comercial;
- necessidade de manter os canais responsivos durante falhas de conectividade com o legado;
- volume estimado de aproximadamente 1 milhão de requisições por dia, podendo chegar a 10 milhões em períodos promocionais.

A questão arquitetural central é:

> **Como permitir que consulta, ajuste e decisão de disponibilidade de limite operem com baixa dependência do legado, mantendo consistência e coexistência com o ambiente atual?**

---

# Direcionamento arquitetural

A proposta introduz um **novo sistema de gestão operacional de limites**, responsável por:

- consulta de limite;
- ajuste de limite;
- manutenção do estado operacional;
- decisão relacionada à disponibilidade de limite para autorização.

O sistema legado continua responsável pelas demais capacidades de cartões.

A coexistência é tratada explicitamente por meio de:

- **API Gateway** para roteamento das chamadas;
- novo sistema como autoridade operacional do limite;
- integração assíncrona no fluxo **Novo Sistema → Legado**;
- sincronização no fluxo **Legado → Novo Sistema**;
- banco operacional próprio para garantir consistência e concorrência;
- infraestrutura AWS escalável e observável.

---

# Arquitetura lógica

A visão lógica foi modelada em **C4 Nível 2 — Containers**.

Fluxo simplificado:

```text
Aplicativo / Web / Atendimento
            │
            ▼
       API Gateway
            │
      ┌─────┴───────────────┐
      │                     │
      ▼                     ▼
Operações de limite     Demais operações
      │                     │
      ▼                     ▼
Novo sistema              Legado
de limites
```

O novo sistema é composto logicamente por:

- **Limit API**
  - consulta e ajuste de limite;

- **Limit Authorization API**
  - decisão relacionada à disponibilidade de limite;

- **Limit Service**
  - autoridade operacional do limite;
  - regras de limite;
  - consistência;
  - concorrência;
  - idempotência;

- **Operational Database**
  - armazenamento do estado operacional;

- **Legacy Integration Worker**
  - sincronização assíncrona do novo sistema para o legado;

- **Legacy Sync Worker**
  - sincronização de alterações relevantes originadas no legado.

---

# Fluxos principais

## Consulta e ajuste de limite

```text
Canal
  │
  ▼
API Gateway
  │
  ▼
Limit API
  │
  ▼
Limit Service
  │
  ▼
Operational Database
```

Após o ajuste ser confirmado no novo sistema, o valor passa a ser imediatamente válido para novas consultas e decisões relacionadas ao limite.

A atualização do legado ocorre posteriormente.

---

## Decisão relacionada à disponibilidade de limite

```text
Origem de autorização
        │
        ▼
Limit Authorization API
        │
        ▼
Limit Service
        │
        ▼
Operational Database
```

O novo sistema utiliza seu próprio estado operacional.

O legado não participa do caminho crítico dessa decisão.

---

## Sincronização Novo Sistema → Legado

```text
Novo sistema
     │
     ▼
Mensageria
     │
     ▼
Legacy Integration Worker
     │
     ▼
Legado
```

Objetivos:

- desacoplar o novo sistema da latência do legado;
- absorver picos;
- controlar vazão;
- permitir novas tentativas;
- proteger o legado contra sobrecarga.

---

## Sincronização Legado → Novo Sistema

```text
Legado
  │
  ▼
Mecanismo de captura
  │
  ▼
Legacy Sync Worker
  │
  ▼
Novo sistema
```

O mecanismo concreto depende das capacidades reais do legado e poderá utilizar:

- eventos;
- Captura de Alterações de Dados;
- réplica de leitura;
- tabela ou visão de integração;
- sincronização incremental.

A arquitetura lógica não assume uma tecnologia sem conhecer o ambiente existente.

---

# Decisões arquiteturais

As principais decisões estão documentadas em Architecture Decision Records (ADRs), ou Registros de Decisão Arquitetural.

## ADR-001 — Novo sistema de limites em coexistência com o legado

Define:

- criação de uma nova capacidade especializada em limites;
- manutenção do legado para as demais funcionalidades;
- escopo do novo sistema;
- coexistência entre os ambientes.

Arquivo:

```text
docs/adrs/ADR-001-novo-sistema-limites-coexistencia-legado.md
```

---

## ADR-002 — Roteamento de capacidades por API Gateway

Define:

- operações de limite direcionadas ao novo sistema;
- demais operações mantidas no legado;
- desacoplamento dos canais;
- ausência de regras de negócio no gateway.

Arquivo:

```text
docs/adrs/ADR-002-roteamento-capacidades-api-gateway.md
```

---

## ADR-003 — Sincronização bidirecional entre novo sistema e legado

Define:

- fluxo assíncrono Novo Sistema → Legado;
- Legacy Integration Worker;
- fluxo Legado → Novo Sistema;
- Legacy Sync Worker;
- idempotência;
- checkpoint;
- reconciliação.

Arquivo:

```text
docs/adrs/ADR-003-sincronizacao-bidirecional-novo-sistema-legado.md
```

---

## ADR-004 — Autoridade operacional, consistência e concorrência

Define:

- novo sistema como autoridade operacional do limite;
- consistência forte dentro do novo sistema;
- consistência eventual com o legado;
- controle de concorrência;
- operações atômicas;
- idempotência.

Arquivo:

```text
docs/adrs/ADR-004-autoridade-operacional-consistencia-concorrencia-limite.md
```

---

## ADR-005 — Infraestrutura AWS e escalabilidade

Define a infraestrutura proposta utilizando:

- AWS Web Application Firewall (AWS WAF);
- Amazon API Gateway;
- Amazon Elastic Container Service (Amazon ECS);
- AWS Fargate;
- Amazon Aurora PostgreSQL;
- Amazon Simple Queue Service (Amazon SQS);
- Dead Letter Queue (DLQ);
- Amazon CloudWatch;
- AWS Identity and Access Management (AWS IAM);
- AWS Secrets Manager;
- AWS Key Management Service (AWS KMS).

Arquivo:

```text
docs/adrs/ADR-005-infraestrutura-aws-escalabilidade.md
```

---

# Infraestrutura AWS

A implementação proposta utiliza serviços gerenciados da Amazon Web Services (AWS).

Visão simplificada:

```text
Canais
  │
  ▼
AWS WAF
  │
  ▼
Amazon API Gateway
  │
  ▼
Application Load Balancer
  │
  ▼
Amazon ECS + AWS Fargate
  │
  ├── APIs
  ├── Limit Service
  ├── Legacy Integration Worker
  └── Legacy Sync Worker
  │
  ▼
Amazon Aurora PostgreSQL

Novo Sistema
  │
  ▼
Amazon SQS
  │
  ▼
Legacy Integration Worker
  │
  ▼
Sistema Legado
```

A escolha da infraestrutura busca atender ao problema sem introduzir complexidade desnecessária.

Por isso, a proposta não adota inicialmente:

- Kubernetes;
- Kafka;
- Redis como autoridade do limite;
- barramento de eventos sem necessidade comprovada.

Esses componentes poderiam ser reavaliados caso novos requisitos surgissem.

---

# Escalabilidade

A estratégia de escalabilidade considera três pontos principais.

## APIs e serviços

Os workloads executados no Amazon ECS com AWS Fargate podem escalar horizontalmente.

## Banco operacional

O Amazon Aurora PostgreSQL fornece persistência transacional e alta disponibilidade.

O dimensionamento final deve ser validado por testes de carga.

## Integração com o legado

O Amazon SQS funciona como buffer.

O Legacy Integration Worker processa as mensagens respeitando a capacidade segura do legado.

```text
Pico de tráfego
      │
      ▼
Novo sistema escala
      │
      ▼
Fila absorve o excesso
      │
      ▼
Worker processa na vazão segura
      │
      ▼
Legado protegido
```

Para eventos previsíveis, como Black Friday, a estratégia não deve depender apenas de escalabilidade reativa.

Devem ser considerados:

- testes de carga;
- pré-escalonamento;
- validação de quotas;
- revisão da capacidade do banco;
- revisão da capacidade do legado.

---

# Consistência e concorrência

O novo sistema é a autoridade operacional do limite.

Isso significa que:

```text
Ajuste confirmado
      │
      ▼
Novo estado passa a valer
      │
      ├── consultas usam o novo valor
      └── decisões de limite usam o novo valor
```

A sincronização com o legado ocorre posteriormente.

Dentro do novo sistema são utilizados princípios como:

- transações locais;
- operações atômicas;
- versionamento;
- atualização condicional;
- idempotência;
- controle de concorrência.

O objetivo é impedir situações como:

- sobrescrita concorrente;
- processamento duplicado;
- duas operações consumindo o mesmo limite disponível.

---

# Escopo e limites da proposta

## Incluído

- consulta de limite;
- ajuste de limite;
- estado operacional do limite;
- decisão relacionada à disponibilidade de limite;
- integração com o legado;
- escalabilidade;
- disponibilidade;
- segurança;
- observabilidade.

## Não incluído

- substituição completa do sistema legado;
- reconstrução do ecossistema de cartões;
- fraude;
- risco;
- regras de bandeira;
- autorização completa da transação;
- processos não descritos no estudo de caso.

Essa delimitação é intencional.

A proposta busca responder ao problema apresentado sem introduzir hipóteses ou responsabilidades que não foram fornecidas.

---

# Estrutura sugerida do repositório

```text
.
├── README.md
│
├── diagrams/
│   ├── arquitetura-logica-c4-nivel-2.drawio
│   ├── arquitetura-infraestrutura-aws.drawio
│   │
│   └── exports/
│       ├── arquitetura-logica-c4-nivel-2.png
│       └── arquitetura-infraestrutura-aws.png
│
├── docs/
│   ├── case/
│   │   └── estudo-caso.md
│   │
│   ├── adrs/
│   │   ├── ADR-001-novo-sistema-limites-coexistencia-legado.md
│   │   ├── ADR-002-roteamento-capacidades-api-gateway.md
│   │   ├── ADR-003-sincronizacao-bidirecional-novo-sistema-legado.md
│   │   ├── ADR-004-autoridade-operacional-consistencia-concorrencia-limite.md
│   │   └── ADR-005-infraestrutura-aws-escalabilidade.md
│   │
│   └── apresentacao/
│       ├── briefing-notebooklm-apresentacao-case-itau.md
│       ├── prompt-notebooklm-case-itau.md
│       └── apresentacao-case-itau.pdf

```

---

# Diagramas

## Arquitetura lógica — C4 Nível 2

O diagrama apresenta:

- canais;
- API Gateway;
- novo sistema de limites;
- sistema legado;
- fluxo de autorização;
- fluxo assíncrono Novo Sistema → Legado;
- fluxo Legado → Novo Sistema;
- responsabilidades principais.

Arquivo editável:

```text
diagrams/arquitetura-logica-c4-nivel-2.drawio
```

Imagem para apresentação:

```text
diagrams/exports/arquitetura-logica-c4-nivel-2.png
```

---

## Arquitetura de infraestrutura AWS

O diagrama apresenta:

- entrada das APIs;
- componentes executados na AWS;
- escalabilidade;
- banco operacional;
- mensageria;
- workers;
- observabilidade;
- segurança;
- conectividade com o legado.

Arquivo editável:

```text
diagrams/arquitetura-infraestrutura-aws.drawio
```

Imagem para apresentação:

```text
diagrams/exports/arquitetura-infraestrutura-aws.png
```

---

# Ordem recomendada de leitura

Para compreender a proposta de forma progressiva:

1. **README**
   - visão geral e contexto;

2. **Diagrama lógico C4 Nível 2**
   - entendimento da solução;

3. **ADR-001**
   - definição do escopo;

4. **ADR-002**
   - roteamento entre novo sistema e legado;

5. **ADR-003**
   - sincronização bidirecional;

6. **ADR-004**
   - consistência, concorrência e autoridade operacional;

7. **Diagrama de infraestrutura AWS**
   - implementação da arquitetura lógica;

8. **ADR-005**
   - justificativas da infraestrutura e escalabilidade.

---

# Principais trade-offs

| Decisão                   | Benefício                             | Trade-off                                |
| ------------------------- | ------------------------------------- | ---------------------------------------- |
| Novo sistema de limites   | Independência operacional do legado   | Necessidade de sincronização             |
| API Gateway               | Desacoplamento dos canais             | Novo componente crítico de entrada       |
| Integração assíncrona     | Disponibilidade e proteção do legado  | Consistência eventual                    |
| Banco relacional          | Transações e controle de concorrência | Necessidade de dimensionamento cuidadoso |
| Amazon SQS                | Buffer e desacoplamento               | Idempotência e monitoramento de backlog  |
| Amazon ECS + AWS Fargate  | Menor carga operacional               | Dependência do ecossistema AWS           |
| Coexistência com o legado | Escopo e risco controlados            | Necessidade de reconciliação             |

---

# Premissas

A proposta considera apenas as informações fornecidas no estudo de caso.

Alguns pontos dependem do ambiente real e devem ser validados em uma fase de detalhamento:

- mecanismo disponível para capturar alterações do legado;
- capacidade máxima segura do legado;
- topologia de rede corporativa;
- mecanismos existentes de autenticação e autorização;
- sistemas responsáveis por fraude, risco e demais etapas da autorização;
- distribuição real do tráfego;
- pico de requisições por segundo;
- requisitos formais de nível de serviço.

Onde essas informações não foram fornecidas, a arquitetura apresenta alternativas ou mantém a decisão tecnologicamente aberta.

---

# Critérios de sucesso da solução

A proposta será considerada bem-sucedida quando:

- consulta e ajuste de limite não dependerem de chamada síncrona obrigatória ao legado;
- o novo limite estiver disponível para decisões subsequentes;
- a indisponibilidade do legado não interromper as operações de limite;
- alterações realizadas no novo sistema forem posteriormente refletidas no legado;
- alterações relevantes originadas no legado chegarem ao novo sistema;
- operações concorrentes forem tratadas de forma segura;
- requisições repetidas não gerarem efeitos duplicados;
- picos puderem ser absorvidos sem sobrecarregar diretamente o legado;
- falhas de integração forem observáveis e reprocessáveis.

---

# Mensagem central

> A proposta introduz uma capacidade especializada para gestão operacional de limites, mantendo o legado responsável pelas demais funções do ecossistema de cartões. O novo sistema opera de forma independente no caminho crítico, garante consistência sobre o limite e utiliza integração assíncrona para proteger e sincronizar o legado.

---

# Observação final

Este repositório contém material adicional às imagens solicitadas no estudo de caso com o objetivo de tornar explícitos:

- o raciocínio arquitetural;
- as decisões tomadas;
- os trade-offs considerados;
- as premissas utilizadas.

Os diagramas permanecem os principais artefatos de entrega.

As ADRs complementam os desenhos e registram as justificativas das decisões apresentadas.
