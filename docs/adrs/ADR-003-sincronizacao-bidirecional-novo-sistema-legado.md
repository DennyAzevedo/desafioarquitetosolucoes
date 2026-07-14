# ADR-003 — Sincronização bidirecional entre o novo sistema de limites e o sistema legado

## Status

**Proposta**

## Contexto

A arquitetura proposta introduz um novo sistema especializado em:

- consulta de limite;
- ajuste de limite;
- manutenção do estado operacional necessário para decisões relacionadas à disponibilidade de limite.

O sistema legado continua ativo e responsável pelas demais capacidades do ecossistema de cartões.

Isso cria a necessidade de manter informações relevantes sincronizadas entre os dois sistemas.

Existem dois fluxos distintos:

```text
Novo sistema → Legado
```

e:

```text
Legado → Novo sistema
```

Esses fluxos possuem características diferentes e não devem ser tratados da mesma forma.

### Fluxo Novo → Legado

Alterações realizadas no novo sistema, como ajuste de limite, precisam ser posteriormente refletidas no legado.

Entretanto, o legado possui:

- interface síncrona;
- latência média elevada;
- disponibilidade limitada;
- capacidade que não deve ser diretamente exposta aos picos dos canais digitais.

Portanto, a atualização do legado não deve fazer parte do caminho síncrono da operação de ajuste de limite.

### Fluxo Legado → Novo sistema

O legado continua sendo a origem de informações relevantes que o novo sistema precisa conhecer.

Exemplos:

- criação de cartão;
- associação a conta ou contrato;
- definição inicial de limite;
- alteração de status relevante ao domínio de limite;
- outras mudanças necessárias para manter o novo sistema operacionalmente consistente.

O estudo de caso não informa qual mecanismo técnico o legado disponibiliza para expor essas mudanças.

Por isso, a arquitetura deve prever um componente lógico de sincronização sem assumir antecipadamente uma tecnologia específica.

## Forças de decisão

- O novo sistema não pode depender da disponibilidade imediata do legado.
- Alterações realizadas no novo sistema precisam ser refletidas no legado.
- Alterações relevantes originadas no legado precisam chegar ao novo sistema.
- O fluxo de atualização para o legado deve absorver picos e controlar vazão.
- O fluxo de entrada vindo do legado deve evitar consultas desnecessárias e sobrecarga.
- A solução deve suportar falhas temporárias.
- O processamento deve evitar duplicidade.
- O mecanismo de captura do legado deve permanecer adaptável às capacidades reais existentes.
- A integração não deve introduzir acoplamento desnecessário ao modelo interno do legado.

## Decisão

A integração entre o novo sistema e o sistema legado será bidirecional e desacoplada por componentes específicos de integração.

Serão considerados dois fluxos independentes.

---

# 1. Fluxo Novo sistema → Legado

Alterações realizadas no novo sistema serão publicadas de forma assíncrona.

Fluxo lógico:

```text
Cliente / Canal
      │
      ▼
Novo sistema de limites
      │
      ├── atualiza seu estado operacional
      ├── confirma a operação
      └── publica uma atualização
               │
               ▼
           Mensageria
               │
               ▼
Legacy Integration Worker
               │
               ▼
Sistema legado
```

O novo sistema confirma a operação com base em seu próprio estado operacional.

Ele não espera a atualização do legado para responder ao canal.

## Responsabilidades do Legacy Integration Worker

- consumir mensagens de atualização;
- controlar a vazão enviada ao legado;
- adaptar o contrato entre os sistemas;
- tratar falhas temporárias;
- realizar novas tentativas de processamento;
- evitar processamento duplicado;
- registrar falhas permanentes para tratamento posterior;
- manter rastreabilidade da sincronização.

## Objetivos do fluxo assíncrono

- desacoplar o novo sistema da latência do legado;
- evitar propagação da indisponibilidade do legado;
- absorver picos;
- proteger o legado contra excesso de chamadas;
- permitir reprocessamento.

---

# 2. Fluxo Legado → Novo sistema

As alterações relevantes originadas no legado serão capturadas por um componente lógico denominado:

> **Legacy Sync Worker**

Fluxo lógico:

```text
Sistema legado
      │
      ▼
Mecanismo de captura de alterações
      │
      ▼
Legacy Sync Worker
      │
      ▼
Novo sistema de limites
```

## Responsabilidades do Legacy Sync Worker

- identificar alterações relevantes;
- transformar os dados para o modelo esperado pelo novo sistema;
- manter checkpoint de processamento;
- evitar duplicidade;
- reprocessar falhas;
- atualizar o novo sistema;
- registrar métricas e falhas de sincronização.

## Mecanismo de captura

O mecanismo concreto dependerá das capacidades disponíveis no legado.

Alternativas possíveis:

### Eventos

O legado publica eventos sempre que uma informação relevante muda.

Exemplos:

```text
CardCreated
CardUpdated
InitialLimitDefined
CardStatusChanged
```

#### Vantagens

- baixo acoplamento;
- atualização próxima do tempo real;
- ausência de polling.

#### Limitações

- depende de capacidade já existente ou de alteração no legado.

---

### Captura de Alterações de Dados

A Captura de Alterações de Dados identifica mudanças ocorridas no banco de dados a partir de mecanismos próprios do banco ou de seu log transacional.

#### Vantagens

- reduz consultas repetitivas;
- permite capturar alterações de forma incremental;
- pode evitar mudanças na aplicação legada.

#### Limitações

- depende do banco e da infraestrutura existentes;
- exige governança sobre quais alterações devem ser propagadas.

---

### Réplica de leitura ou base de integração

O worker consulta uma réplica ou base preparada para integração.

#### Vantagens

- reduz impacto sobre o banco principal;
- permite consultas incrementais.

#### Limitações

- pode existir atraso de replicação;
- exige infraestrutura adicional.

---

### Tabela ou visão de integração

O legado disponibiliza uma estrutura específica com alterações relevantes.

Exemplo lógico:

```text
integration_card_changes
```

O worker processa apenas registros ainda não consumidos ou posteriores ao último checkpoint.

#### Vantagens

- simples;
- explícito;
- baixo acoplamento ao modelo interno.

#### Limitações

- exige manutenção da estrutura de integração.

---

### Consulta direta às tabelas internas

O worker consulta diretamente as tabelas do legado.

#### Vantagens

- pode exigir menor mudança inicial.

#### Limitações

- forte acoplamento ao modelo físico;
- risco de quebra por mudança de esquema;
- maior risco de impacto sobre o banco operacional.

#### Decisão

Não será a opção preferencial.

Será considerada apenas quando não houver mecanismo de integração mais adequado.

---

# 3. Idempotência

Os dois fluxos deverão ser idempotentes.

Isso significa que a mesma atualização poderá ser processada mais de uma vez sem gerar efeitos duplicados.

Exemplo:

```text
Mensagem A
Mensagem A
Mensagem A
```

O resultado final deve ser equivalente a:

```text
Mensagem A processada uma única vez
```

A estratégia concreta de idempotência será definida no novo sistema e nos workers.

---

# 4. Checkpoint

O Legacy Sync Worker deverá manter um checkpoint.

O checkpoint registra o último ponto processado com sucesso.

Exemplo lógico:

```text
Última alteração processada:
2026-07-14T10:35:12
```

ou:

```text
Último identificador processado:
987654
```

Isso permite:

- retomar o processamento;
- evitar perda de dados;
- limitar reprocessamentos;
- acompanhar atraso de sincronização.

A forma concreta dependerá do mecanismo de captura utilizado.

---

# 5. Tratamento de falhas

## Falha do legado no fluxo Novo → Legado

O novo sistema continua operando.

A atualização permanece pendente para processamento posterior.

O worker deverá:

- tentar novamente;
- aplicar espera progressiva;
- limitar número de tentativas;
- registrar falha permanente;
- permitir reprocessamento controlado.

## Falha do novo sistema no fluxo Legado → Novo

O worker deverá:

- preservar o ponto de processamento;
- interromper ou reter o item;
- tentar novamente;
- evitar avanço incorreto do checkpoint.

## Falha permanente

A atualização deverá ser direcionada para tratamento específico.

A tecnologia concreta poderá utilizar:

- fila de mensagens não processadas;
- armazenamento de falhas;
- mecanismo equivalente.

A definição específica será feita na arquitetura de infraestrutura.

---

# 6. Reconciliação

Mesmo com integração confiável, divergências podem ocorrer.

Por isso, a solução deverá prever reconciliação periódica.

Objetivos:

- identificar registros ausentes;
- identificar diferenças de estado;
- detectar falhas silenciosas;
- corrigir inconsistências.

A reconciliação não faz parte do caminho crítico.

Ela funciona como mecanismo complementar de confiabilidade.

---

# 7. Separação entre integração e regra de negócio

Os workers não serão responsáveis por decidir regras de negócio de limite.

Eles serão responsáveis por:

- transportar;
- adaptar;
- controlar;
- sincronizar.

As regras de limite permanecem no novo sistema de limites.

Isso evita duplicação de lógica entre:

- novo sistema;
- workers;
- legado.

---

# 8. Alternativas consideradas

## 8.1 Atualização síncrona do legado

Fluxo:

```text
Canal
  │
  ▼
Novo sistema
  │
  ▼
Legado
  │
  ▼
Resposta
```

### Vantagens

- atualização imediata do legado;
- fluxo simples de compreender.

### Desvantagens

- herda a latência do legado;
- herda sua indisponibilidade;
- reduz escalabilidade;
- transfere picos diretamente ao sistema legado.

### Motivo da rejeição

Conflita diretamente com os requisitos de disponibilidade e responsividade.

---

## 8.2 Polling frequente diretamente no legado

### Vantagens

- implementação simples;
- não exige eventos.

### Desvantagens

- gera carga desnecessária;
- pode repetir consultas sem mudança;
- aumenta acoplamento;
- pode escalar mal.

### Motivo da rejeição como estratégia preferencial

Pode ser utilizado de forma incremental e controlada quando necessário, mas não deve ser a primeira escolha se houver mecanismo de captura mais eficiente.

---

## 8.3 Sincronização bidirecional com workers dedicados

### Vantagens

- separa responsabilidades;
- desacopla os sistemas;
- permite controle de vazão;
- permite reprocessamento;
- adapta-se às capacidades reais do legado.

### Desvantagens

- aumenta a quantidade de componentes;
- exige observabilidade;
- exige controle de idempotência;
- exige reconciliação.

### Motivo da escolha

É a alternativa mais adequada para manter coexistência entre novo sistema e legado sem introduzir dependência síncrona.

---

# 9. Consequências positivas

- O novo sistema permanece disponível mesmo com indisponibilidade do legado.
- O legado não recebe diretamente os picos dos canais.
- Alterações podem ser reprocessadas.
- O mecanismo Legado → Novo pode ser adaptado ao ambiente real.
- A lógica de integração fica isolada.
- O novo sistema pode escalar independentemente.

## Consequências negativas

- A sincronização passa a ser eventualmente consistente.
- Pode existir atraso entre os sistemas.
- São necessários mecanismos de idempotência.
- São necessários checkpoints.
- É necessário monitorar atraso e falhas.
- Divergências exigem reconciliação.

---

# 10. Riscos e mitigações

## Atraso excessivo na sincronização

**Mitigação:**

- monitorar atraso;
- escalar workers;
- controlar backlog;
- estabelecer alertas.

## Duplicidade de mensagens

**Mitigação:**

- processamento idempotente;
- identificação única da operação;
- controle de estado.

## Perda de atualização

**Mitigação:**

- checkpoint;
- mensageria confiável;
- reprocessamento;
- reconciliação.

## Sobrecarga do legado

**Mitigação:**

- controle de vazão;
- processamento em lote quando adequado;
- espera progressiva;
- limitação de concorrência.

## Acoplamento ao modelo interno do legado

**Mitigação:**

- encapsular acesso no Legacy Sync Worker;
- preferir mecanismos de integração estáveis;
- evitar acesso direto a tabelas internas quando houver alternativa.

---

# 11. Critérios de sucesso

- Ajustes realizados no novo sistema são posteriormente refletidos no legado.
- Falhas do legado não interrompem operações de limite.
- Alterações relevantes originadas no legado chegam ao novo sistema.
- O processamento é idempotente.
- O fluxo Legado → Novo pode ser retomado a partir de checkpoint.
- A carga enviada ao legado é controlada.
- Falhas são observáveis e reprocessáveis.
- Existe mecanismo de reconciliação.
- A tecnologia concreta de captura pode ser definida sem alterar a responsabilidade lógica dos componentes.

---

# 12. Fora de escopo desta ADR

- escolha do serviço de mensageria;
- escolha do mecanismo definitivo de Captura de Alterações de Dados;
- escolha entre eventos, réplica ou polling incremental;
- configuração de filas;
- tempo exato de retry;
- quantidade de tentativas;
- modelo interno do checkpoint;
- serviço específico da Amazon Web Services;
- detalhamento do esquema de dados;
- implementação interna dos workers.
