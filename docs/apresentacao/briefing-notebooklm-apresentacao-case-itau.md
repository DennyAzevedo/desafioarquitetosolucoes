# Briefing para NotebookLM — Apresentação do Estudo de Caso Itaú

## Objetivo

Montar uma apresentação técnica, objetiva, executiva e defensável para o estudo de caso de **Gestão de Limites e Autorização em Canais Digitais**.

A apresentação deve demonstrar:

- entendimento correto do problema;
- proposta de solução viável;
- decisões arquiteturais justificadas;
- clareza sobre escopo e limites da solução;
- visão lógica e visão de infraestrutura;
- riscos, trade-offs e benefícios;
- capacidade de comunicação arquitetural.

---

# 1. Contexto do problema

O estudo de caso apresenta um cenário em que:

- o cliente pode consultar e ajustar limite por múltiplos canais;
- o novo limite precisa ficar disponível rapidamente;
- a autorização subsequente precisa considerar o limite mais atualizado possível;
- os canais não podem ficar dependentes da disponibilidade do sistema legado;
- o sistema legado possui alta latência e disponibilidade limitada;
- o volume pode crescer significativamente, especialmente em períodos promocionais.

A proposta não é substituir todo o legado.

A proposta é resolver especificamente o domínio de:

- consulta de limite;
- ajuste de limite;
- decisão relacionada à disponibilidade de limite para autorização.

As demais capacidades do ecossistema de cartões permanecem no legado ou em outros sistemas existentes.

---

# 2. Mensagem central da solução

A solução proposta cria um **novo sistema especializado em gestão operacional de limites**, desacoplado do legado para as operações de limite, mantendo coexistência com o ambiente atual.

A arquitetura adota:

- **API Gateway** como ponto de entrada e roteamento;
- **novo sistema de limites** como autoridade operacional do limite;
- **integração assíncrona Novo → Legado** para propagar atualizações;
- **sincronização Legado → Novo** para refletir criação de cartões e outras mudanças relevantes;
- **banco operacional transacional** para garantir consistência;
- **AWS** como plataforma de infraestrutura escalável e observável.

---

# 3. Princípios da proposta

A apresentação deve deixar claro os seguintes princípios:

1. **Resolver o problema solicitado, sem ampliar indevidamente o escopo**.
2. **Não substituir o legado por completo**.
3. **Desacoplar apenas o domínio de limite**.
4. **Usar o novo sistema como autoridade operacional do limite**.
5. **Preservar o legado para as demais capacidades**.
6. **Evitar dependência síncrona do legado nas operações de limite**.
7. **Usar integração assíncrona para proteger o legado**.
8. **Garantir consistência e controle de concorrência no novo sistema**.
9. **Usar uma infraestrutura AWS simples, viável e proporcional**.
10. **Evitar overengineering**.

---

# 4. Arquitetura lógica consolidada

## Canais

- Aplicativo Móvel
- Internet Banking / Web
- Central de Atendimento

## Entrada

- API Gateway

## Novo sistema

- Limit API
- Limit Authorization API
- Limit Service
- Operational Database

## Integração

- Mensageria / fila para fluxo Novo → Legado
- Legacy Integration Worker
- Legacy Sync Worker
- mecanismo de captura do legado, a definir conforme capacidade real:
  - eventos;
  - Captura de Alterações de Dados;
  - réplica;
  - integração incremental.

## Sistema legado

- continua responsável pelas demais funcionalidades de cartões;
- origina criação de cartões e outras mudanças relevantes.

---

# 5. Fluxos principais

## Fluxo 1 — Consulta e ajuste de limite

```text
App / Web / Atendimento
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

Quando houver ajuste:

- o novo sistema confirma a alteração;
- o novo limite passa a valer imediatamente;
- a atualização do legado é feita depois, de forma assíncrona.

---

## Fluxo 2 — Autorização sob a perspectiva de limite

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

A decisão usa o estado mais atualizado do novo sistema.

O legado não participa do caminho crítico dessa decisão.

---

## Fluxo 3 — Sincronização Novo → Legado

```text
Novo sistema
     │
     ▼
Fila / Mensageria
     │
     ▼
Legacy Integration Worker
     │
     ▼
Legado
```

Objetivo:

- proteger o legado contra pico;
- desacoplar a resposta ao canal;
- permitir retry;
- controlar vazão.

---

## Fluxo 4 — Sincronização Legado → Novo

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

Objetivo:

- refletir criação de cartões;
- refletir limite inicial;
- refletir mudanças relevantes ao domínio de limite.

---

# 6. Decisões arquiteturais principais

## ADR-001

Criar um novo sistema de gestão operacional de limites em coexistência com o legado.

## ADR-002

Usar API Gateway para rotear:

- operações de limite → novo sistema;
- demais operações → legado.

## ADR-003

Usar sincronização bidirecional entre novo sistema e legado.

## ADR-004

Definir o novo sistema como autoridade operacional do limite.

## ADR-005

Usar uma infraestrutura AWS simples e escalável com:

- AWS WAF
- Amazon API Gateway
- Amazon ECS com AWS Fargate
- Amazon Aurora PostgreSQL
- Amazon SQS
- Amazon CloudWatch
- AWS IAM
- AWS Secrets Manager
- AWS KMS

---

# 7. Pontos que devem ser enfatizados na apresentação

1. A proposta é **viável e proporcional**.
2. O foco está no **domínio de limite**, não no ecossistema completo de cartões.
3. O novo sistema elimina a dependência síncrona do legado para consulta, ajuste e decisão de limite.
4. O legado continua no ecossistema.
5. A sincronização com o legado é necessária e foi considerada nos dois sentidos.
6. O controle de concorrência e a idempotência foram tratados.
7. A infraestrutura escolhida evita complexidade desnecessária.
8. O modelo é escalável para períodos de pico.
9. O backlog na fila pode crescer sem derrubar o legado.
10. A solução é defensável mesmo com informações incompletas do case.

---

# 8. Estrutura sugerida da apresentação

## Slide 1 — Título e objetivo

- Estudo de Caso — Gestão de Limites e Autorização em Canais Digitais
- objetivo da proposta

## Slide 2 — Problema e requisitos

- baixa disponibilidade e alta latência do legado
- novo limite precisa valer rapidamente
- canais não podem parar
- pico de demanda

## Slide 3 — Direcionamento arquitetural

- o que será resolvido
- o que permanece no legado
- mensagem central da solução

## Slide 4 — Arquitetura lógica C4 Nível 2

Inserir o diagrama lógico principal.

## Slide 5 — Fluxo de ajuste de limite

Usar um pequeno fluxograma ou infográfico.

## Slide 6 — Fluxo de autorização

Usar um pequeno fluxograma ou infográfico.

## Slide 7 — Sincronização com o legado

Mostrar:
- Novo → Legado
- Legado → Novo

## Slide 8 — Consistência, concorrência e idempotência

Mostrar:
- novo sistema como autoridade operacional;
- transação local;
- atualização assíncrona do legado.

## Slide 9 — Arquitetura de infraestrutura AWS

Inserir o diagrama de infraestrutura.

## Slide 10 — Escalabilidade, resiliência e proteção do legado

- ECS/Fargate
- Aurora
- SQS
- auto scaling
- DLQ
- controle de vazão

## Slide 11 — Trade-offs e riscos

- coexistência com o legado
- consistência eventual entre sistemas
- necessidade de reconciliação
- dependência da capacidade real do legado para o fluxo Legado → Novo

## Slide 12 — Conclusão

- solução resolve o problema
- mantém escopo controlado
- é tecnicamente correta e viável

---

# 9. Sugestões de infográficos para o NotebookLM

O NotebookLM pode ajudar a gerar ilustrações ou estrutura visual para:

## Infográfico 1 — “Antes e Depois”

### Antes
- canais dependem do legado;
- alta latência;
- indisponibilidade afeta consulta e ajuste.

### Depois
- canais usam API Gateway;
- operações de limite usam novo sistema;
- legado é atualizado depois;
- canais continuam operando.

---

## Infográfico 2 — “Fluxo de Ajuste de Limite”

Etapas:
1. canal solicita ajuste;
2. API Gateway roteia;
3. novo sistema atualiza o limite;
4. novo valor já está disponível;
5. fila envia atualização ao legado.

---

## Infográfico 3 — “Fluxo de Autorização por Limite”

Etapas:
1. origem de autorização chama API;
2. novo sistema consulta estado atual;
3. decide com base no limite operacional;
4. responde sem depender do legado.

---

## Infográfico 4 — “Proteção do Legado”

Mostrar:
- pico chega ao novo sistema;
- fila absorve excesso;
- worker respeita capacidade do legado;
- legado não recebe tempestade de chamadas.

---

## Infográfico 5 — “Coexistência com o Legado”

Mostrar:
- operações de limite no novo sistema;
- demais operações continuam no legado;
- dois fluxos de sincronização.

---

# 10. Estilo desejado da apresentação

A apresentação deve ser:

- profissional;
- limpa;
- objetiva;
- executiva;
- visualmente moderna;
- tecnicamente sólida;
- sem excesso de texto por slide.

Preferências visuais:

- cores sóbrias;
- ícones simples;
- blocos claros;
- diagramas legíveis;
- destaques visuais para “problema”, “solução”, “benefício” e “trade-off”.

Evitar:

- excesso de detalhes operacionais;
- muitos parágrafos;
- siglas sem explicação;
- promessas exageradas;
- componentes desnecessários.

---

# 11. Mensagens-chave para a fala

- “A proposta resolve o recorte solicitado, sem tentar redesenhar todo o ecossistema.”
- “O novo sistema passa a ser a autoridade operacional do limite.”
- “O legado sai do caminho crítico das operações de limite, mas continua no ecossistema.”
- “A integração assíncrona protege o legado e melhora a disponibilidade dos canais.”
- “A infraestrutura escolhida é simples, escalável e proporcional ao problema.”
- “A solução foi pensada para ser defensável com base nas informações realmente fornecidas.”

---

# 12. Instrução final ao NotebookLM

Use esse material para gerar uma apresentação de aproximadamente 10 a 12 slides, com foco em arquitetura de solução, alto impacto visual e clareza executiva, mantendo o escopo estritamente aderente ao estudo de caso.

Priorize:

- estrutura narrativa;
- diagramas claros;
- infográficos enxutos;
- bullets curtos;
- notas do apresentador com a explicação técnica essencial.
