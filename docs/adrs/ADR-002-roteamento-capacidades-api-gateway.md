# ADR-002 — Roteamento de capacidades por API Gateway

## Status

**Proposta**

## Contexto

O estudo de caso exige que aplicativo, web e central de atendimento continuem disponíveis e responsivos, inclusive durante falhas de conectividade com o sistema legado.

Ao mesmo tempo, a solução proposta introduz um novo sistema especializado em:

- consulta de limite;
- ajuste de limite;
- decisão relacionada à disponibilidade de limite para autorização.

As demais capacidades do ecossistema de cartões permanecem no sistema legado.

Isso cria a necessidade de coexistência entre:

- o novo sistema de gestão de limites;
- o sistema legado.

Os canais digitais não devem conhecer diretamente essa divisão interna.

Também não é desejável que cada canal implemente sua própria lógica para decidir:

- quando chamar o novo sistema;
- quando chamar o legado;
- como tratar alterações futuras de roteamento.

Portanto, é necessário um ponto de entrada capaz de centralizar o roteamento das chamadas.

## Forças de decisão

- Os canais devem permanecer desacoplados da localização física das capacidades.
- Operações de limite devem ser direcionadas ao novo sistema.
- Demais operações devem continuar sendo direcionadas ao legado.
- O roteamento deve poder evoluir sem exigir mudanças em todos os canais.
- A solução deve permitir coexistência entre novo sistema e legado.
- O ponto de entrada deve aplicar controles comuns de segurança e tráfego.
- A indisponibilidade do legado não deve impedir o acesso às operações de limite.
- O roteamento deve ser explícito e observável.

## Decisão

Será utilizado um **API Gateway — Application Programming Interface Gateway**, ou Gateway de Interface de Programação de Aplicações, como ponto de entrada lógico para os canais.

O API Gateway será responsável por identificar a capacidade solicitada e direcionar a chamada para o destino apropriado.

A regra inicial será:

```text
Aplicativo / Web / Central de Atendimento
                    │
                    ▼
               API Gateway
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
Operações de limite     Demais operações
          │                   │
          ▼                   ▼
Novo sistema             Sistema legado
de limites
```

As operações inicialmente direcionadas ao novo sistema serão:

- consulta de limite;
- ajuste de limite.

As demais operações continuarão sendo direcionadas ao sistema legado.

A autorização relacionada à disponibilidade de limite poderá utilizar uma entrada dedicada e privada, caso sua origem seja um sistema corporativo interno e não os canais digitais.

Essa entrada também deverá aplicar controles equivalentes de:

- autenticação;
- autorização;
- proteção contra abuso;
- rastreabilidade;
- observabilidade.

A decisão sobre utilizar o mesmo gateway ou um gateway privado dedicado será tomada na arquitetura de infraestrutura.

## Responsabilidades do API Gateway

### Roteamento

Direcionar cada chamada para:

- novo sistema de limites;
- sistema legado;
- outro sistema autorizado, quando aplicável.

### Segurança de entrada

Aplicar controles como:

- autenticação;
- autorização;
- validação de origem;
- proteção contra abuso;
- limitação de taxa.

### Padronização

Fornecer um ponto comum para:

- políticas de acesso;
- cabeçalhos;
- correlação de requisições;
- tratamento de erros;
- observabilidade.

### Desacoplamento

Evitar que os canais conheçam:

- endereço do novo sistema;
- endereço do legado;
- detalhes de infraestrutura;
- mudanças futuras de roteamento.

## Estratégia de roteamento

O roteamento deverá ser baseado na capacidade ou operação solicitada.

Exemplo lógico:

```text
GET /limits
        │
        ▼
Novo sistema de limites
```

```text
PUT /limits
        │
        ▼
Novo sistema de limites
```

```text
GET /other-card-operation
        │
        ▼
Sistema legado
```

A nomenclatura definitiva das rotas não faz parte desta ADR.

O princípio é:

> O canal chama uma interface estável, enquanto o gateway decide qual sistema atende a capacidade.

## Tratamento da indisponibilidade

### Falha do novo sistema de limites

As operações de limite poderão ficar indisponíveis ou operar conforme estratégia de contingência específica.

Não haverá fallback automático para o legado sem análise explícita, pois isso poderia:

- utilizar dados desatualizados;
- quebrar a consistência;
- produzir comportamento diferente do novo sistema.

### Falha do legado

As operações de limite continuarão sendo direcionadas ao novo sistema.

As demais operações que ainda dependem do legado poderão ficar indisponíveis ou seguir a estratégia já existente no ecossistema.

O API Gateway não transforma o legado em um sistema altamente disponível.

Ele apenas impede que a indisponibilidade do legado afete capacidades que já foram desacopladas.

## Alternativas consideradas

### 1. Cada canal chama diretamente o novo sistema e o legado

#### Vantagens

- menor número de componentes;
- roteamento explícito no cliente.

#### Desvantagens

- duplicação de lógica;
- maior acoplamento;
- necessidade de alterar múltiplos canais a cada mudança;
- maior exposição dos sistemas internos;
- políticas de segurança distribuídas.

#### Motivo da rejeição

Aumenta o acoplamento dos canais e dificulta a evolução da solução.

---

### 2. Novo sistema substitui completamente a entrada do legado

#### Vantagens

- ponto único de entrada;
- simplificação aparente para os canais.

#### Desvantagens

- o novo sistema passaria a intermediar capacidades fora do seu escopo;
- aumento desnecessário de responsabilidade;
- risco de criar um novo gargalo;
- maior acoplamento com funcionalidades do legado.

#### Motivo da rejeição

O novo sistema deve permanecer limitado ao domínio de limites.

---

### 3. API Gateway centraliza o roteamento entre novo sistema e legado

#### Vantagens

- desacoplamento dos canais;
- coexistência explícita;
- roteamento centralizado;
- políticas comuns;
- evolução independente dos canais;
- observabilidade centralizada.

#### Desvantagens

- introduz um novo ponto de infraestrutura;
- exige alta disponibilidade;
- exige governança de rotas;
- pode se tornar gargalo se mal dimensionado.

#### Motivo da escolha

É a alternativa que melhor suporta a coexistência entre sistemas sem ampliar o escopo do novo sistema.

## Consequências positivas

- Os canais não precisam conhecer a topologia interna.
- Operações de limite podem evoluir independentemente do legado.
- O roteamento fica centralizado.
- Políticas de segurança podem ser aplicadas de forma consistente.
- A observabilidade de entrada é simplificada.
- Mudanças futuras de destino não exigem alteração nos canais.

## Consequências negativas

- O gateway se torna um componente crítico.
- Sua indisponibilidade pode afetar múltiplas capacidades.
- É necessário controlar configuração e versionamento de rotas.
- Políticas excessivas no gateway podem aumentar latência.

## Riscos e mitigações

### API Gateway se tornar gargalo

**Mitigação:**

- alta disponibilidade;
- escalabilidade automática;
- testes de carga;
- monitoramento de latência e erro.

### Roteamento incorreto

**Mitigação:**

- configuração versionada;
- testes automatizados;
- validação por ambiente;
- observabilidade por rota.

### Acoplamento excessivo ao gateway

**Mitigação:**

- manter lógica de negócio fora do gateway;
- limitar o gateway a funções de entrada e roteamento;
- evitar transformações complexas.

### Fallback incorreto para o legado

**Mitigação:**

- não realizar fallback automático para operações de limite;
- definir comportamento de contingência de forma explícita.

## Critérios de sucesso

- Aplicativo, web e central de atendimento utilizam um ponto de entrada estável.
- Operações de consulta e ajuste de limite são direcionadas ao novo sistema.
- Demais operações continuam sendo direcionadas ao legado.
- A indisponibilidade do legado não impede o acesso às operações de limite.
- Mudanças de roteamento podem ser realizadas sem alterar os canais.
- O gateway não contém regras de negócio do domínio de limites.

## Fora de escopo desta ADR

- escolha do serviço específico de API Gateway na Amazon Web Services;
- configuração de Virtual Private Cloud;
- definição de sub-redes;
- certificados;
- políticas detalhadas de autenticação;
- modelo final de rotas;
- detalhes de balanceamento de carga;
- estratégia de cache;
- regras internas do novo sistema de limites.
