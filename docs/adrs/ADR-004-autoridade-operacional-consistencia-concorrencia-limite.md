# ADR-004 — Autoridade operacional, consistência e controle de concorrência do limite

## Status

**Proposta**

## Contexto

O estudo de caso exige que:

- o cliente possa consultar e ajustar o limite por diferentes canais;
- o novo limite seja refletido rapidamente;
- uma autorização subsequente considere o limite mais atualizado possível;
- a solução continue operando mesmo quando houver falha de conectividade com o sistema legado.

A arquitetura proposta introduz um novo sistema especializado em gestão operacional de limites, coexistindo com o sistema legado.

Isso cria uma decisão arquitetural fundamental:

> Qual sistema deve ser considerado a referência operacional para o limite utilizado nas consultas, ajustes e decisões relacionadas à disponibilidade de limite?

Se o novo sistema confirmar um ajuste, mas a autorização continuar dependendo do estado ainda não atualizado no legado, o requisito principal do estudo de caso não será atendido.

Também é necessário tratar operações concorrentes.

Exemplos:

- dois ajustes de limite ocorrendo quase ao mesmo tempo;
- uma autorização ocorrendo enquanto o limite está sendo ajustado;
- duas autorizações tentando utilizar o mesmo saldo disponível;
- repetição da mesma requisição por timeout ou nova tentativa do cliente.

Portanto, a solução precisa definir:

- autoridade operacional;
- modelo de consistência;
- controle de concorrência;
- idempotência;
- comportamento diante de divergências temporárias com o legado.

## Forças de decisão

- O ajuste confirmado precisa ser imediatamente considerado pelo novo sistema.
- A autorização relacionada à disponibilidade de limite precisa usar o estado operacional mais atualizado disponível.
- O legado não pode permanecer como dependência síncrona obrigatória para consulta, ajuste ou decisão de limite.
- O novo sistema precisa impedir que operações concorrentes consumam ou alterem o mesmo limite de forma incorreta.
- Requisições repetidas não podem gerar efeitos duplicados.
- A integração com o legado é assíncrona e, portanto, eventualmente consistente.
- O modelo deve ser simples o suficiente para ser implementado, operado e explicado.
- Não devem ser introduzidos mecanismos distribuídos complexos sem necessidade comprovada.

## Decisão

O **novo sistema de limites será a autoridade operacional para o estado de limite utilizado por**:

- consulta;
- ajuste;
- decisão relacionada à disponibilidade de limite.

O sistema legado continuará responsável pelas demais capacidades do ecossistema de cartões e receberá as alterações de limite de forma assíncrona.

A regra principal será:

```text
Ajuste confirmado no novo sistema
            │
            ▼
Novo estado passa a valer imediatamente
            │
            ├── consultas usam o novo estado
            └── autorizações usam o novo estado
```

A atualização do legado ocorre posteriormente:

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

A sincronização com o legado não participa da confirmação da operação ao canal.

# 1. Autoridade operacional

## Novo sistema de limites

Será a referência operacional para o limite atual utilizado nas capacidades do novo domínio.

Isso significa que, após um ajuste confirmado:

- o novo valor está disponível para novas consultas;
- o novo valor é considerado nas decisões relacionadas à disponibilidade de limite;
- não é necessário aguardar a atualização do legado.

## Sistema legado

Continua responsável pelas capacidades fora do escopo do novo sistema.

Durante a coexistência, poderá existir uma diferença temporária entre:

- o limite operacional no novo sistema;
- a cópia ainda não sincronizada no legado.

Essa diferença é aceitável dentro da arquitetura proposta, desde que:

- o novo sistema continue sendo a referência para as operações de limite migradas;
- a sincronização seja monitorada;
- falhas possam ser reprocessadas;
- divergências possam ser reconciliadas.

# 2. Consistência forte dentro do novo sistema

As operações que alteram ou dependem do mesmo estado de limite deverão utilizar consistência forte dentro do novo sistema.

Isso inclui:

- ajuste de limite;
- leitura do estado usado para decisão;
- atualização do valor disponível;
- eventual reserva ou consumo associado à decisão de limite;
- liberação ou reversão, quando aplicável.

Essas operações deverão ser confirmadas em transação local no banco operacional.

Exemplo:

```text
Requisição
   │
   ▼
Validar estado atual
   │
   ▼
Aplicar regra
   │
   ▼
Atualizar limite
   │
   ▼
Commit
   │
   ▼
Responder
```

A resposta de sucesso somente será enviada após a confirmação da transação local.

# 3. Consistência eventual com o legado

A integração entre o novo sistema e o legado será eventualmente consistente.

Isso significa que:

```text
Novo sistema atualizado
        │
        ▼
Legado ainda não atualizado
        │
        ▼
Sincronização assíncrona
        │
        ▼
Estados convergem
```

Esse comportamento é intencional.

O requisito principal é que a operação de limite não dependa da disponibilidade imediata do legado.

A consistência eventual será controlada por:

- mensageria;
- processamento idempotente;
- novas tentativas;
- monitoramento;
- reconciliação.

# 4. Concorrência

O novo sistema deverá impedir atualizações concorrentes incorretas.

A estratégia inicial será baseada em:

- versionamento do registro;
- atualização condicional;
- transações curtas;
- reavaliação da regra em caso de conflito.

Exemplo lógico de versão:

```text
credit_limit = 10.000
version = 15
```

Uma atualização espera encontrar:

```text
version = 15
```

Após a alteração:

```text
credit_limit = 12.000
version = 16
```

Se outra operação já tiver alterado o registro e a versão não for mais a esperada, a operação deverá:

1. identificar o conflito;
2. reler o estado atual;
3. reavaliar a regra;
4. tentar novamente somente quando fizer sentido.

Isso evita sobrescrever silenciosamente uma atualização concorrente.

# 5. Operações atômicas

Quando uma decisão relacionada ao limite exigir alteração do valor disponível, essa alteração deverá ser atômica.

Exemplo conceitual:

```text
Verificar se existe limite suficiente
            +
Atualizar o estado
```

devem ocorrer como uma única operação transacional.

Não deve existir um fluxo como:

```text
1. Ler limite disponível
2. Sair da transação
3. Decidir
4. Atualizar depois
```

porque duas requisições concorrentes poderiam ler o mesmo valor e ambas serem aprovadas incorretamente.

A operação deverá garantir que a condição ainda seja válida no momento da atualização.

Exemplo conceitual:

```text
Atualizar somente se:
limite disponível >= valor solicitado
```

# 6. Idempotência

Operações de alteração deverão ser idempotentes.

Isso é necessário porque uma mesma requisição pode ser enviada novamente por:

- timeout;
- retry do cliente;
- falha de rede;
- reprocessamento.

Exemplo:

```text
Ajuste de limite
operation_id = ABC123
```

Se a mesma operação for recebida novamente com o mesmo identificador:

```text
operation_id = ABC123
```

o sistema não deverá aplicar o ajuste novamente.

O resultado deverá ser recuperado ou reproduzido de forma segura.

A estratégia concreta poderá utilizar:

- identificador único da operação;
- registro de idempotência;
- chave de negócio;
- combinação adequada ao caso de uso.

# 7. Ajuste de limite durante autorização

Ajuste e autorização podem ocorrer simultaneamente.

Exemplo:

```text
T1 — cliente ajusta o limite
T2 — autorização é recebida
```

A decisão deverá utilizar o estado efetivamente confirmado no momento da transação.

Se o ajuste já tiver sido confirmado:

```text
Autorização usa o novo limite
```

Se o ajuste ainda não tiver sido confirmado:

```text
Autorização usa o último estado confirmado
```

Não haverá leitura de estado parcialmente atualizado.

# 8. Alterações originadas no legado

O legado pode continuar originando informações relevantes para o novo sistema.

Quando uma alteração válida chegar pelo fluxo:

```text
Legado → Legacy Sync Worker → Novo sistema
```

ela deverá ser aplicada de forma controlada e versionada.

O tratamento deverá considerar:

- idempotência;
- ordem quando necessária;
- conflito com alterações mais recentes;
- atualização do estado operacional somente após validação.

A regra exata para conflitos dependerá do tipo de informação.

Exemplos:

- criação de cartão;
- limite inicial;
- bloqueio;
- encerramento;
- outra alteração relevante.

Não será adotada uma regra genérica de “última atualização vence” para todos os casos sem considerar a semântica da informação.

# 9. Fonte operacional e sistema de registro

A arquitetura distingue dois conceitos.

## Autoridade operacional do limite

É o sistema usado para:

- consulta;
- ajuste;
- decisão relacionada à disponibilidade de limite.

Essa responsabilidade pertence ao novo sistema.

## Sistema de registro das demais capacidades

O legado continua responsável pelas capacidades de cartões fora do escopo do novo sistema.

Essa distinção permite coexistência sem exigir que um único sistema seja responsável por todo o domínio de cartões.

# 10. Alternativas consideradas

## 10.1 Manter o legado como autoridade operacional do limite

### Vantagens

- menor mudança conceitual;
- ausência de duplicidade temporária de estado.

### Desvantagens

- ajuste continua dependente da latência do legado;
- autorização pode usar valor desatualizado;
- indisponibilidade do legado afeta o novo fluxo;
- não atende adequadamente ao requisito central.

### Motivo da rejeição

O novo limite não estaria disponível de forma independente e imediata.

## 10.2 Utilizar cache como autoridade operacional

### Vantagens

- baixa latência;
- alta capacidade de leitura.

### Desvantagens

- cache não é a melhor autoridade para estado financeiro;
- maior risco de perda ou divergência;
- complexidade de consistência;
- concorrência mais difícil de controlar.

### Motivo da rejeição

O estado de limite precisa de persistência transacional e controle consistente.

## 10.3 Novo sistema como autoridade operacional do limite

### Vantagens

- ajuste refletido imediatamente;
- autorização usa o estado mais recente confirmado;
- independência do legado;
- melhor controle de concorrência;
- permite escalabilidade independente.

### Desvantagens

- exige sincronização com o legado;
- cria consistência eventual entre sistemas;
- requer reconciliação.

### Motivo da escolha

Atende diretamente ao requisito principal do estudo de caso.

# 11. Consequências positivas

- O novo limite passa a valer imediatamente após o commit.
- Consulta e decisão de limite utilizam o mesmo estado operacional.
- O legado deixa de ser dependência síncrona para essas capacidades.
- Operações concorrentes podem ser controladas de forma local.
- Requisições repetidas podem ser tratadas com idempotência.
- O modelo permanece simples e defensável.

# 12. Consequências negativas

- O novo sistema passa a manter estado próprio.
- Pode existir divergência temporária com o legado.
- É necessário controlar conflitos concorrentes.
- É necessário manter idempotência.
- É necessário reconciliar falhas de sincronização.

# 13. Riscos e mitigações

## Duas operações alteram o mesmo limite simultaneamente

**Mitigação:**

- versionamento;
- atualização condicional;
- transação curta;
- reavaliação após conflito.

## Duas autorizações utilizam o mesmo saldo disponível

**Mitigação:**

- operação atômica;
- condição de saldo suficiente no momento da atualização;
- transação local.

## Requisição repetida gera efeito duplicado

**Mitigação:**

- identificador único;
- idempotência;
- recuperação do resultado anterior.

## Estado do legado fica temporariamente diferente

**Mitigação:**

- sincronização assíncrona;
- monitoramento;
- retry;
- reconciliação.

## Alteração antiga do legado sobrescreve estado mais recente

**Mitigação:**

- versionamento;
- checkpoint;
- validação temporal ou sequencial;
- regra de conflito baseada na semântica da operação.

# 14. Critérios de sucesso

- Após um ajuste confirmado, consultas subsequentes retornam o novo limite.
- Após um ajuste confirmado, decisões subsequentes relacionadas à disponibilidade de limite utilizam o novo estado.
- A operação não depende da atualização imediata do legado.
- Atualizações concorrentes não sobrescrevem silenciosamente estados mais recentes.
- Operações que consomem ou reservam limite são atômicas.
- Requisições repetidas não geram efeitos duplicados.
- Divergências temporárias com o legado são observáveis e reconciliáveis.

# 15. Fora de escopo desta ADR

- tecnologia específica do banco de dados;
- modelo físico de tabelas;
- linguagem de programação;
- framework;
- estratégia detalhada de autorização completa da transação;
- fraude;
- risco;
- regras de bandeira;
- escolha do serviço de mensageria;
- escolha da infraestrutura Amazon Web Services.
