# ADR-005 — Infraestrutura AWS e estratégia de escalabilidade

## Status

**Proposta**

## Contexto

As ADRs anteriores definiram uma solução lógica composta por:

- API Gateway para roteamento das capacidades;
- novo sistema de gestão operacional de limites;
- banco operacional próprio;
- integração assíncrona no fluxo Novo Sistema → Legado;
- Legacy Integration Worker para atualizar o legado de forma controlada;
- Legacy Sync Worker para capturar alterações relevantes no fluxo Legado → Novo Sistema.

O estudo de caso também estabelece que:

- o sistema legado possui latência média de aproximadamente 800 milissegundos;
- o legado possui disponibilidade limitada fora do horário comercial;
- os canais devem continuar disponíveis e responsivos mesmo durante falhas de conectividade com o legado;
- o volume estimado é de aproximadamente 1 milhão de requisições por dia;
- em datas promocionais, o volume pode chegar a aproximadamente 10 milhões de requisições por dia.

O objetivo desta ADR é definir uma infraestrutura AWS capaz de executar a arquitetura lógica proposta com:

- alta disponibilidade;
- escalabilidade horizontal;
- isolamento do legado;
- processamento assíncrono;
- segurança;
- observabilidade;
- simplicidade operacional.

Esta ADR não pretende definir todos os serviços possíveis da AWS.

A escolha deve permanecer proporcional ao problema apresentado.

---

## Forças de decisão

- As APIs do novo sistema precisam escalar horizontalmente.
- Os workers precisam escalar de acordo com o volume pendente.
- O banco precisa oferecer transações consistentes e alta disponibilidade.
- A fila precisa absorver picos sem repassá-los imediatamente ao legado.
- O legado precisa ser protegido contra excesso de requisições.
- Os componentes do novo sistema não devem ficar publicamente expostos sem necessidade.
- Segredos e credenciais não devem ficar armazenados no código ou nas imagens dos containers.
- A infraestrutura precisa ser observável.
- O volume diário informado não é suficiente para determinar sozinho o pico de requisições por segundo.
- A solução deve permitir testes de carga e ajuste de capacidade antes de eventos previsíveis, como Black Friday.

---

## Decisão

A solução será implantada na Amazon Web Services (AWS) utilizando, como baseline:

- AWS Web Application Firewall (AWS WAF);
- Amazon API Gateway;
- Application Load Balancer interno, quando necessário para integração privada com os serviços;
- Amazon Elastic Container Service (Amazon ECS);
- AWS Fargate;
- Amazon Aurora PostgreSQL;
- Amazon Simple Queue Service (Amazon SQS);
- Dead Letter Queue para mensagens não processadas;
- Amazon CloudWatch;
- AWS Secrets Manager;
- AWS Key Management Service (AWS KMS);
- AWS Identity and Access Management (IAM);
- Virtual Private Cloud (VPC);
- conectividade privada com o ambiente do legado.

Para o fluxo Legado → Novo Sistema, o mecanismo de captura permanecerá condicionado às capacidades reais do legado.

O AWS Database Migration Service (AWS DMS) poderá ser utilizado para Captura de Alterações de Dados quando:

- o banco de origem for suportado;
- houver acesso apropriado ao mecanismo de logs;
- a solução for compatível com as restrições operacionais do legado.

Caso contrário, o Legacy Sync Worker utilizará outro mecanismo previsto na ADR-003.

---

# 1. Visão de infraestrutura

```text
                    Internet / Rede Corporativa
                              │
                              ▼
                         AWS WAF
                              │
                              ▼
                     Amazon API Gateway
                              │
                ┌─────────────┴─────────────┐
                │                           │
                ▼                           ▼
      Novo Sistema de Limites       Demais operações
                │                           │
                ▼                           ▼
       Application Load               Sistema Legado
       Balancer interno                    │
                │                          │
                ▼                          │
        Amazon ECS / Fargate               │
        ┌───────────────────┐              │
        │ Limit API         │              │
        │ Authorization API │              │
        │ Limit Service     │              │
        └─────────┬─────────┘              │
                  │                        │
                  ▼                        │
         Aurora PostgreSQL                 │
                  │                        │
                  │ Novo → Legado          │
                  ▼                        │
             Amazon SQS                    │
                  │                        │
                  ▼                        │
      Legacy Integration Worker ───────────┘
           Amazon ECS / Fargate

Sistema Legado
      │
      ▼
Mecanismo de captura
      │
      ▼
Legacy Sync Worker
Amazon ECS / Fargate
      │
      ▼
Novo Sistema de Limites
```

---

# 2. Entrada e proteção das APIs

## AWS WAF — Web Application Firewall

O AWS WAF será utilizado na entrada pública quando aplicável.

Responsabilidades:

- proteção contra padrões conhecidos de ataque;
- bloqueio de requisições indevidas;
- regras de limitação e proteção de entrada;
- integração com a camada de exposição das APIs.

O WAF não substitui:

- autenticação;
- autorização;
- validação de negócio.

---

## Amazon API Gateway

O Amazon API Gateway será o ponto de entrada lógico para os canais.

Responsabilidades:

- publicar as interfaces de programação;
- aplicar políticas de acesso;
- limitar tráfego quando necessário;
- registrar métricas;
- direcionar as operações de limite para o novo sistema;
- preservar o roteamento das demais operações para o legado.

A configuração exata dependerá da topologia corporativa.

Para os canais digitais, a proposta inicial considera uma API Regional.

Para integrações exclusivamente internas, poderá ser utilizada uma API privada ou mecanismo corporativo equivalente.

---

# 3. Execução das APIs e serviços

## Amazon ECS com AWS Fargate

As APIs, serviços e workers serão executados como containers no Amazon Elastic Container Service utilizando AWS Fargate.

Componentes previstos:

- Limit API;
- Authorization API;
- serviço de domínio do novo sistema de limites;
- Legacy Integration Worker;
- Legacy Sync Worker.

A separação física exata entre API e serviço interno poderá ser definida durante o projeto detalhado.

Esta ADR não exige que cada responsabilidade lógica seja obrigatoriamente um deploy independente.

O ponto importante é que os workloads possam:

- ser implantados de forma controlada;
- escalar horizontalmente;
- executar em sub-redes privadas;
- utilizar identidades próprias;
- publicar métricas e logs.

## Motivo da escolha

O Amazon ECS com AWS Fargate permite executar containers sem administrar diretamente servidores ou clusters de máquinas virtuais.

Isso reduz a carga operacional da solução sem introduzir a complexidade de uma plataforma Kubernetes sem necessidade demonstrada.

---

# 4. Escalabilidade das APIs

Os serviços síncronos deverão ser stateless sempre que possível.

O estado operacional permanecerá no banco.

Isso permite adicionar ou remover tasks conforme a demanda.

O Amazon ECS Service Auto Scaling poderá utilizar métricas como:

- utilização de CPU;
- utilização de memória;
- quantidade de requisições;
- métricas customizadas.

Exemplo lógico:

```text
Aumento de tráfego
       │
       ▼
Métrica ultrapassa o limite
       │
       ▼
ECS aumenta a quantidade de tasks
       │
       ▼
Carga distribuída entre as instâncias
```

Para eventos previsíveis, como Black Friday, não será utilizada apenas escalabilidade reativa.

A estratégia deverá incluir:

- teste de carga antecipado;
- aumento programado da capacidade mínima;
- validação de quotas da AWS;
- validação da capacidade do banco;
- validação da capacidade da fila;
- validação da vazão permitida para o legado.

---

# 5. Banco operacional

## Amazon Aurora PostgreSQL

O novo sistema utilizará Amazon Aurora compatível com PostgreSQL como banco operacional.

Responsabilidades:

- armazenar o estado operacional do limite;
- garantir transações;
- suportar controle de concorrência;
- suportar idempotência;
- manter os dados necessários ao funcionamento do novo sistema.

## Motivos da escolha

O domínio de limite exige:

- transações;
- consistência;
- controle de concorrência;
- integridade de dados.

Um banco relacional é adequado para essas necessidades.

O Aurora PostgreSQL permite:

- compatibilidade com PostgreSQL;
- serviço gerenciado;
- alta disponibilidade;
- utilização de instâncias em múltiplas Zonas de Disponibilidade.

## Alta disponibilidade

O cluster deverá possuir capacidade distribuída entre múltiplas Zonas de Disponibilidade.

A aplicação utilizará o endpoint apropriado do cluster.

A configuração final de:

- tamanho das instâncias;
- quantidade de réplicas;
- parâmetros do banco;

será determinada por testes de carga.

## Réplicas de leitura

Réplicas de leitura não serão adicionadas apenas por padrão.

Elas serão utilizadas quando:

- houver carga de leitura suficiente;
- existirem consultas que possam utilizar réplica sem comprometer a consistência exigida.

As decisões críticas de limite devem utilizar o estado consistente necessário à operação.

---

# 6. Mensageria para atualização do legado

## Amazon SQS — Simple Queue Service

O fluxo:

```text
Novo Sistema → Legado
```

utilizará Amazon SQS.

Fluxo:

```text
Novo sistema de limites
          │
          ▼
      Amazon SQS
          │
          ▼
Legacy Integration Worker
          │
          ▼
        Legado
```

## Responsabilidades da fila

- desacoplar o novo sistema do legado;
- absorver picos;
- armazenar mensagens temporariamente;
- permitir processamento posterior;
- permitir novas tentativas;
- permitir escalabilidade do worker.

## Tipo de fila

A escolha inicial será uma fila Standard, salvo se for demonstrada necessidade de ordenação estrita.

Uma fila First-In-First-Out (FIFO), ou Primeiro a Entrar, Primeiro a Sair, deverá ser utilizada somente quando:

- a ordem das atualizações for indispensável;
- a chave de ordenação puder ser definida corretamente.

O uso de FIFO não será adotado apenas por precaução.

---

# 7. Dead Letter Queue

Mensagens que não puderem ser processadas após o número configurado de tentativas serão encaminhadas para uma Dead Letter Queue (DLQ), ou Fila de Mensagens Não Processadas.

Objetivos:

- isolar falhas;
- permitir análise;
- impedir retry infinito;
- permitir reprocessamento controlado.

A existência de mensagens na DLQ deverá gerar alerta operacional.

Uma DLQ não deve ser tratada como armazenamento permanente.

---

# 8. Escalabilidade do Legacy Integration Worker

O Legacy Integration Worker escalará de acordo com:

- quantidade de mensagens pendentes;
- idade da mensagem mais antiga;
- capacidade permitida do legado.

A escalabilidade não será baseada apenas na capacidade disponível na AWS.

O worker deverá respeitar o limite seguro do legado.

Exemplo:

```text
Fila cresce
   │
   ▼
Existe capacidade no legado?
   │
   ├── Sim → aumentar consumidores até o limite seguro
   │
   └── Não → manter backlog e processar na vazão permitida
```

Esse comportamento é fundamental.

A fila deve proteger o legado, não apenas acelerar o consumo.

---

# 9. Fluxo Legado → Novo Sistema

O Legacy Sync Worker será executado no Amazon ECS com AWS Fargate.

O mecanismo de origem será definido conforme as capacidades do legado.

Possibilidades:

- eventos;
- Captura de Alterações de Dados;
- réplica de leitura;
- tabela ou visão de integração;
- sincronização incremental.

## AWS DMS como opção

O AWS Database Migration Service poderá ser utilizado para Captura de Alterações de Dados.

Não será definido como obrigatório.

Seu uso dependerá de:

- banco de origem suportado;
- acesso ao log transacional;
- permissões disponíveis;
- impacto operacional;
- topologia de rede;
- requisitos de segurança.

Caso o legado já publique eventos, essa opção poderá ser preferível.

Caso exista uma réplica ou estrutura de integração, o Legacy Sync Worker poderá consumi-la diretamente.

---

# 10. Rede e isolamento

A nova solução será executada em uma Virtual Private Cloud.

## Sub-redes públicas

Devem conter apenas componentes que realmente precisem de exposição pública.

## Sub-redes privadas

Devem conter:

- workloads do Amazon ECS;
- workers;
- banco de dados.

O banco não deverá possuir exposição pública.

A comunicação entre a AWS e o legado deverá utilizar conectividade privada.

A tecnologia dependerá do ambiente existente.

Alternativas possíveis:

- AWS Direct Connect;
- Virtual Private Network (VPN);
- Transit Gateway;
- peering entre redes, quando tecnicamente aplicável;
- conectividade corporativa já existente.

Esta ADR não assume uma topologia corporativa específica.

---

# 11. Segurança

## AWS Identity and Access Management

Cada workload deverá utilizar permissões próprias.

Exemplos:

- Limit Service acessa apenas os recursos necessários;
- Legacy Integration Worker acessa apenas sua fila e a integração autorizada;
- Legacy Sync Worker acessa apenas os recursos necessários à sincronização.

Não serão utilizadas credenciais AWS estáticas dentro dos containers.

---

## AWS Secrets Manager

Será utilizado para armazenar informações sensíveis, como:

- credenciais de banco;
- segredos de integração;
- chaves de acesso a sistemas externos, quando necessárias.

Segredos não devem ser:

- armazenados no código;
- incluídos na imagem do container;
- registrados em logs.

---

## AWS Key Management Service

Será utilizado para gerenciamento das chaves de criptografia dos serviços que suportem integração com o AWS KMS.

---

# 12. Observabilidade

## Amazon CloudWatch

Será utilizado para:

- logs;
- métricas;
- dashboards;
- alarmes.

## Métricas mínimas das APIs

- quantidade de requisições;
- latência;
- taxa de erro;
- utilização de CPU;
- utilização de memória;
- quantidade de tasks.

## Métricas mínimas do banco

- utilização de CPU;
- conexões;
- latência;
- capacidade;
- falhas;
- contenção relevante.

## Métricas mínimas da fila

- quantidade de mensagens pendentes;
- idade da mensagem mais antiga;
- taxa de entrada;
- taxa de processamento;
- mensagens na DLQ.

## Métricas mínimas dos workers

- mensagens processadas;
- erros;
- retries;
- tempo de processamento;
- atraso de sincronização;
- quantidade de operações pendentes.

---

# 13. Dimensionamento

Os volumes informados no estudo de caso representam aproximadamente:

```text
1 milhão de requisições por dia
≈ 11,6 requisições por segundo em média
```

e:

```text
10 milhões de requisições por dia
≈ 115,7 requisições por segundo em média
```

Esses valores são apenas médias matemáticas.

Eles não devem ser utilizados isoladamente para dimensionar a solução.

Em eventos promocionais, o tráfego pode se concentrar em períodos curtos.

Portanto, o dimensionamento final deverá considerar:

- pico de requisições por segundo;
- distribuição temporal;
- proporção entre leitura e escrita;
- quantidade de autorizações concorrentes;
- latência desejada;
- comportamento do banco;
- tamanho do backlog;
- capacidade real do legado.

---

# 14. Estratégia para picos

## APIs

- escalabilidade horizontal;
- capacidade mínima preparada antecipadamente;
- testes de carga.

## Banco

- dimensionamento baseado em teste;
- monitoramento;
- ajustes antes de eventos previsíveis.

## Fila

- absorção do excesso de eventos;
- retenção adequada;
- monitoramento da idade do backlog.

## Worker do legado

- escala limitada pela capacidade segura do legado;
- controle de concorrência;
- processamento gradual.

Princípio:

> O novo sistema pode receber um pico maior do que o legado consegue processar, desde que a diferença seja absorvida de forma segura pela mensageria.

---

# 15. Componentes não adotados inicialmente

## Kubernetes

Não será adotado como requisito inicial.

Motivo:

- o estudo de caso não demonstra necessidade de recursos específicos de Kubernetes;
- Amazon ECS com AWS Fargate atende à execução e escalabilidade dos containers com menor complexidade operacional.

Caso exista uma plataforma Kubernetes corporativa obrigatória e já operacional, essa decisão poderá ser adaptada ao padrão da organização.

---

## Kafka

Não será adotado inicialmente.

Motivo:

- o principal fluxo assíncrono apresentado requer fila e desacoplamento;
- não há requisito explícito de streaming de alto volume, retenção prolongada ou múltiplos consumidores independentes que justifique sua adoção.

Amazon SQS atende ao fluxo inicialmente identificado.

---

## Redis

Não será utilizado como autoridade do limite.

Motivo:

- o estado operacional exige persistência transacional;
- o banco relacional será a referência.

Redis poderá ser considerado futuramente para necessidades específicas de cache, caso métricas demonstrem necessidade.

---

## EventBridge

Não será incluído inicialmente apenas para encaminhar o único fluxo principal de integração assíncrona.

Motivo:

- Amazon SQS atende diretamente ao desacoplamento entre o novo sistema e o Legacy Integration Worker;
- adicionar um barramento de eventos sem necessidade clara aumentaria a quantidade de componentes.

Caso surjam múltiplos consumidores independentes para os mesmos eventos, um barramento poderá ser reavaliado.

---

## Amazon RDS Proxy

Não será obrigatório na arquitetura inicial.

Poderá ser considerado caso testes demonstrem:

- pressão excessiva de conexões;
- abertura e fechamento frequente de conexões;
- benefício operacional para o padrão de escalabilidade escolhido.

A aplicação deverá inicialmente utilizar pool de conexões adequadamente configurado.

---

# 16. Alternativas consideradas

## 16.1 Máquinas virtuais gerenciadas diretamente

### Vantagens

- controle total do ambiente;
- modelo conhecido.

### Desvantagens

- maior esforço operacional;
- necessidade de administrar servidores;
- escalabilidade mais trabalhosa.

### Motivo da rejeição

O Amazon ECS com AWS Fargate reduz a administração da infraestrutura de execução.

---

## 16.2 Amazon Elastic Kubernetes Service

### Vantagens

- grande flexibilidade;
- ecossistema Kubernetes;
- portabilidade.

### Desvantagens

- maior complexidade operacional;
- necessidade de governança adicional;
- não há requisito do estudo de caso que exija Kubernetes.

### Motivo da rejeição como baseline

Não há necessidade demonstrada.

---

## 16.3 Amazon SQS para integração assíncrona

### Vantagens

- serviço gerenciado;
- desacoplamento;
- absorção de picos;
- retry;
- DLQ;
- integração simples com workers.

### Desvantagens

- consistência eventual;
- necessidade de idempotência;
- necessidade de monitorar backlog.

### Motivo da escolha

Atende diretamente à necessidade de proteger o legado e desacoplar a atualização.

---

## 16.4 Banco NoSQL como armazenamento principal

### Vantagens

- alta escalabilidade;
- baixa latência em determinados padrões.

### Desvantagens

- o domínio exige transações e concorrência consistente;
- adicionaria decisões de modelagem que não são necessárias ao problema apresentado.

### Motivo da rejeição como baseline

O banco relacional oferece um modelo mais direto para as invariantes de limite.

---

# 17. Consequências positivas

- APIs podem escalar horizontalmente.
- O banco oferece persistência transacional.
- A fila absorve picos sem sobrecarregar diretamente o legado.
- Workers podem escalar independentemente.
- A infraestrutura utiliza serviços gerenciados.
- O banco e os workloads permanecem em rede privada.
- A solução possui observabilidade centralizada.
- A arquitetura evita componentes sem necessidade demonstrada.

---

# 18. Consequências negativas

- A solução depende de serviços específicos da AWS.
- O uso de vários serviços exige configuração e governança.
- O banco continua sendo um componente crítico de capacidade.
- A integração com o legado depende da conectividade corporativa.
- A escolha do mecanismo Legado → Novo ainda depende das capacidades reais do ambiente.

---

# 19. Riscos e mitigações

## Saturação das APIs

**Mitigação:**

- escalabilidade horizontal;
- testes de carga;
- capacidade mínima;
- alarmes.

## Saturação do banco

**Mitigação:**

- teste de carga;
- dimensionamento;
- pool de conexões;
- monitoramento;
- otimização de consultas.

## Crescimento excessivo da fila

**Mitigação:**

- alarmes;
- escala dos workers dentro do limite seguro;
- monitoramento da idade das mensagens;
- análise da capacidade do legado.

## Sobrecarga do legado

**Mitigação:**

- controle de vazão;
- limite de concorrência;
- fila como buffer;
- retry controlado.

## Falha de integração com o legado

**Mitigação:**

- fila;
- retry;
- DLQ;
- reconciliação;
- observabilidade.

## Mecanismo de captura incompatível com o legado

**Mitigação:**

- manter a estratégia Legado → Novo tecnologicamente aberta até conhecer as capacidades reais.

---

# 20. Critérios de sucesso

- As APIs do novo sistema podem escalar horizontalmente.
- A indisponibilidade do legado não interrompe consulta e ajuste de limite.
- O fluxo Novo → Legado absorve picos sem repassá-los diretamente ao legado.
- O worker respeita a capacidade de processamento do legado.
- O banco suporta as transações e a concorrência necessárias.
- Falhas de processamento são observáveis.
- Mensagens não processadas podem ser isoladas e reprocessadas.
- A infraestrutura pode ser ajustada antes de eventos de pico previsíveis.
- O mecanismo Legado → Novo pode ser adaptado sem alterar a arquitetura lógica.

---

# 21. Fora de escopo desta ADR

- dimensionamento exato de CPU e memória;
- quantidade inicial exata de tasks;
- classe final do Aurora;
- custo mensal da solução;
- mecanismo definitivo de Captura de Alterações de Dados;
- topologia corporativa exata de conectividade;
- estratégia multi-região;
- recuperação de desastre detalhada;
- pipeline de implantação;
- linguagem de programação;
- framework;
- modelo físico do banco.

---

# 22. Arquitetura AWS consolidada

```text
┌─────────────────────────────────────────────────────┐
│                    Entrada                          │
│                                                     │
│       AWS WAF → Amazon API Gateway                  │
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│              Camada de Aplicação                    │
│                                                     │
│  Application Load Balancer interno                  │
│              │                                      │
│              ▼                                      │
│       Amazon ECS + AWS Fargate                      │
│                                                     │
│       - APIs                                        │
│       - Serviço de Limites                          │
│       - Legacy Integration Worker                   │
│       - Legacy Sync Worker                          │
└──────────────┬──────────────────┬───────────────────┘
               │                  │
               ▼                  ▼
┌──────────────────────┐   ┌──────────────────────────┐
│ Aurora PostgreSQL    │   │ Amazon SQS               │
│                      │   │                          │
│ Estado operacional   │   │ Atualizações para legado│
└──────────────────────┘   │ + Dead Letter Queue      │
                           └──────────────┬───────────┘
                                          │
                                          ▼
                                 Legacy Integration
                                      Worker
                                          │
                                          ▼
                                  Sistema Legado

Sistema Legado
      │
      ▼
Eventos / CDC / Réplica / Integração Incremental
      │
      ▼
Legacy Sync Worker
      │
      ▼
Novo Sistema de Limites
```
