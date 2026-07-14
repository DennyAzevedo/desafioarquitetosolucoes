# ADR-001 — Introdução de um novo sistema de gestão operacional de limites em coexistência com o legado

## Status

**Proposta**

## Contexto

O estudo de caso apresenta a necessidade de disponibilizar, de forma consistente, as seguintes capacidades:

- consulta de limite por aplicativo, web e central de atendimento;
- ajuste de limite por qualquer um desses canais;
- atualização do novo limite em tempo suficientemente curto para que transações subsequentes considerem o valor atualizado;
- autorização com base no limite mais atualizado possível;
- continuidade dos canais mesmo quando houver falha de conectividade com o sistema legado;
- suporte a aproximadamente 1 milhão de requisições por dia, podendo chegar a 10 milhões em datas promocionais.

O sistema legado atual:

- possui interface síncrona;
- apresenta latência média de aproximadamente 800 milissegundos;
- possui disponibilidade limitada fora do horário comercial.

O estudo de caso não estabelece que o legado deva ser substituído.

Também não informa:

- como ocorre toda a autorização de cartões;
- quais sistemas executam fraude, risco, bloqueios ou regras de bandeira;
- quais outras capacidades do ecossistema de cartões são atendidas pelo legado;
- como o cartão é cadastrado e mantido internamente.

Portanto, a solução deve resolver o recorte de **gestão de limites e decisão relacionada à disponibilidade de limite**, preservando as demais responsabilidades existentes.

## Forças de decisão

- O novo limite precisa estar disponível rapidamente para consultas e autorizações subsequentes.
- Os canais não podem depender da disponibilidade do legado para operações de limite.
- O legado precisa continuar atendendo às demais capacidades de cartões que não fazem parte deste desafio.
- A solução deve coexistir com o legado.
- O novo sistema precisa receber informações relevantes originadas no legado, como criação de cartões e mudanças necessárias ao domínio de limite.
- Alterações realizadas no novo sistema precisam ser posteriormente refletidas no legado.
- A solução deve suportar picos sem transferir a mesma carga diretamente ao legado.
- A arquitetura deve limitar-se ao escopo apresentado pelo estudo de caso.

## Decisão

Será criado um **novo sistema de gestão operacional de limites**, especializado nas capacidades solicitadas pelo estudo de caso.

Esse sistema será responsável por:

- consultar o limite operacional;
- ajustar o limite;
- manter o estado atualizado necessário para decisões relacionadas à disponibilidade de limite;
- responder à autorização sob a perspectiva de limite;
- operar independentemente da disponibilidade imediata do legado;
- sincronizar alterações relevantes com o sistema legado.

O sistema legado continuará ativo e responsável pelas demais capacidades do ecossistema de cartões que não fazem parte do escopo da nova solução.

A coexistência será explícita:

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

O novo sistema não será definido como substituto geral do legado.

A integração entre os dois sistemas será bidirecional.

### Novo sistema → legado

Alterações realizadas no novo sistema, como ajuste de limite, serão propagadas de forma assíncrona e controlada.

Objetivos:

- evitar que a resposta ao cliente dependa da latência do legado;
- absorver picos;
- respeitar a capacidade de processamento do legado;
- permitir tentativas de reprocessamento em caso de falha.

### Legado → novo sistema

O novo sistema deverá receber alterações relevantes originadas no legado.

Exemplos:

- criação de cartão;
- associação a conta ou contrato;
- definição inicial de limite;
- alteração de status relevante para o domínio de limite;
- outras mudanças necessárias para manter o estado operacional consistente.

O mecanismo concreto de captura dependerá das capacidades existentes do legado.

Alternativas possíveis:

- eventos;
- captura de alterações de dados;
- réplica de leitura;
- tabela ou visão de integração;
- sincronização incremental.

A tecnologia específica será definida na arquitetura de infraestrutura.

## Escopo do novo sistema

### Incluído

- consulta de limite;
- ajuste de limite;
- manutenção do estado operacional do limite;
- decisão de disponibilidade de limite para autorização;
- sincronização com o legado;
- recebimento de alterações relevantes originadas no legado.

### Não incluído

- substituição completa do sistema legado;
- reconstrução de fraude;
- reconstrução de risco;
- regras completas de bandeira;
- cadastro completo de cartões;
- demais funcionalidades do ecossistema de cartões;
- definição de processos não descritos no estudo de caso.

## Alternativas consideradas

### 1. Manter todas as operações de limite diretamente no legado

#### Vantagens

- menor esforço inicial;
- ausência de novo sistema;
- manutenção do modelo atual.

#### Desvantagens

- dependência da latência média de 800 milissegundos;
- propagação da indisponibilidade para os canais;
- dificuldade para responder aos picos previstos;
- acoplamento direto das operações de limite ao legado.

#### Motivo da rejeição

Não atende adequadamente aos requisitos de disponibilidade, responsividade e independência dos canais.

---

### 2. Criar apenas uma camada de cache sobre o legado

#### Vantagens

- redução de parte das leituras;
- menor esforço que um novo sistema operacional.

#### Desvantagens

- o ajuste continua dependente do legado;
- risco de dados desatualizados;
- não resolve corretamente a decisão de disponibilidade de limite;
- não elimina a dependência operacional.

#### Motivo da rejeição

Cache melhora desempenho de leitura, mas não resolve o estado operacional e a consistência necessários ao desafio.

---

### 3. Criar uma nova capacidade especializada em limites e coexistir com o legado

#### Vantagens

- atende diretamente ao escopo do estudo de caso;
- remove o legado do caminho crítico das operações de limite;
- mantém as demais funcionalidades existentes;
- permite sincronização controlada;
- reduz risco de transformação desnecessária;
- permite escalar o novo domínio de forma independente.

#### Desvantagens

- exige sincronização bidirecional;
- introduz coexistência entre sistemas;
- requer controle de consistência e reconciliação;
- adiciona um novo componente operacional.

#### Motivo da escolha

É a alternativa que resolve o problema apresentado sem ampliar o escopo para uma substituição completa do legado.

## Responsabilidades principais

### API Gateway

Responsável por:

- receber chamadas dos canais;
- aplicar controles de entrada;
- rotear operações de limite para o novo sistema;
- manter as demais operações direcionadas ao legado.

### Novo sistema de limites

Responsável por:

- consulta;
- ajuste;
- manutenção do estado operacional;
- decisão relacionada à disponibilidade de limite.

### Worker de integração com o legado

Responsável pelo fluxo:

```text
Novo sistema → legado
```

Funções:

- consumir atualizações assíncronas;
- controlar a vazão;
- tratar falhas;
- aplicar tentativas de reprocessamento;
- adaptar contratos.

### Worker de sincronização do legado

Responsável pelo fluxo:

```text
Legado → novo sistema
```

Funções:

- detectar alterações relevantes;
- transformar dados;
- manter checkpoint;
- evitar duplicidade;
- atualizar o novo sistema.

### Sistema legado

Permanece responsável por:

- capacidades não migradas;
- dados e processos fora do escopo da nova solução;
- origem de informações que continuam sendo criadas ou mantidas nele.

## Consequências positivas

- Os canais deixam de depender diretamente do legado para operações de limite.
- O novo limite pode ser utilizado rapidamente pela nova solução.
- O legado continua atendendo às demais funcionalidades existentes.
- A solução permanece dentro do escopo do estudo de caso.
- Picos podem ser absorvidos sem repasse imediato ao legado.
- A integração pode evoluir conforme as capacidades reais do ambiente.

## Consequências negativas

- Passam a existir dois sistemas que precisam trocar informações.
- É necessário manter sincronização bidirecional.
- Divergências podem ocorrer e precisam ser detectadas.
- A solução exige mecanismos de idempotência e reconciliação.
- O fluxo Legado → Novo depende das capacidades técnicas disponíveis no sistema atual.

## Riscos e mitigações

### Divergência entre o novo sistema e o legado

**Mitigação:**

- processamento idempotente;
- checkpoints;
- reconciliação;
- monitoramento de falhas;
- reprocessamento controlado.

### Sobrecarga do legado

**Mitigação:**

- mensageria;
- controle de vazão;
- worker dedicado;
- tentativas de reprocessamento com espera progressiva.

### Perda de atualização originada no legado

**Mitigação:**

- mecanismo de captura confiável;
- checkpoint persistente;
- reprocessamento;
- reconciliação periódica.

### Acoplamento ao banco do legado

**Mitigação:**

- preferir eventos, captura de alterações, réplica ou estruturas de integração;
- evitar acesso direto a tabelas internas quando houver alternativa;
- encapsular o mecanismo de integração no worker.

### Expansão indevida do escopo

**Mitigação:**

- manter a nova solução limitada ao domínio de limite;
- registrar novas responsabilidades somente quando exigidas;
- avaliar qualquer ampliação por nova decisão arquitetural.

## Critérios de sucesso

- Consulta e ajuste de limite operam sem dependência síncrona obrigatória do legado.
- O novo limite fica disponível para a decisão relacionada à autorização.
- A indisponibilidade do legado não interrompe as operações de limite.
- Alterações realizadas no novo sistema são posteriormente refletidas no legado.
- Alterações relevantes originadas no legado chegam ao novo sistema.
- O volume de integração com o legado é controlado.
- As demais funcionalidades de cartões continuam sendo atendidas pelo legado.
- A solução permanece limitada ao escopo do estudo de caso.

## Fora de escopo desta ADR

- tecnologia do banco de dados;
- serviço de mensageria;
- mecanismo definitivo de captura de alterações;
- escolha de serviços da Amazon Web Services;
- modelo interno detalhado do novo sistema;
- regras completas de autorização;
- fraude;
- risco;
- recuperação de desastre;
- estratégia completa de segurança;
- detalhamento de interfaces de programação.
