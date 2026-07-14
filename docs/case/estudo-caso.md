# Gestão de Limites e Autorização em Canais Digitais.

## Contexto
O time de cartões está reformulando sua plataforma de canais digitais com foco em uma experiencia fluida, segura e integrada para os clientes. Uma das frentes críticas é a gestão de limites e autorização de cartão de crédito, que deve estar disponível de forma consistente em todos os canais (app, web e central de atendimento).

## Desafio
Você foi convidado para propor uma solução para o seguinte cenário:

1. O cliente pode consultar e ajustar seu limite do cartão de crédito por qualquer canal.
2. Após um ajuste, o novo limite deve refletir em tempo real para garantir que transações subsequentes sejam autorizadas com base no valor atualizado.
3. A autorização de transações deve considerar o limite mais atualizado possível, mesmo que a origem seja offline.
4. O sistema atual de cartões é legado e possui uma interface síncrona com latência média de 800ms e disponibilidade limitada fora do horário comercial.
5. Estima-se um tráfego de 1 milhão de requisições por dia, podendo chegar a 10 milhões em datas promocionais (ex.: black Friday).
6. Os canais devem permanecer disponíveis e responsivos, mesmo em momentos de falha de conectividade com o sistema legado.

## Entregáveis Esperados
Você deverá preparar uma apresentação (Whiteboard, draw.io, quadro visual, ppt) contendo duas visões complementares:

1. Arquitetura Lógica de Alto Nível (ex.: C4Model, Domínios, Fluxograma)
    - Componentes principais e suas responsabilidades.
    - Fluxo de dados entre canais, camada de negócio e sistema legado.
    - Justificativas de decisões técnicas e trade-offs adotados.
2. Arquitetura de Infraestrutura (Baixo Nível - Infraestrutura)
    - Proposta de infraestrutura para suportar a arquitetura lógica.
    - Estratégias para consistência e atualização em tempo real.
    - Escolha de serviços (ex.: filas, APIs, cache, mensageria, bancos).
    - Estratégia de deployment (ex.: containers, serveless, VMs).
    - Considerações de segurança, escalabilidade, monitoramento e resiliência.
    - Comunicação com o sistema legado (ex.: VPN, VPC peering, API Gateway).
    - Como a arquitetura pode escalar em cenários de pico. 


## Formato da apresentação
### Duração total: 1h 10min
- 30 minutos para sua explicação continua da solução.
- 20 minutos de perguntas e discussões sobre sua solução.
- 10 minutos para você fazer perguntas gerais.
- Ferramenta: DrawIO

## Dicas e Detalhes importantes
- Não esqueça de compartilhar o desenho ao final da reunião (deve ser imagem exportada).
- Use sua criatividade, a ideia é mostrar seu conhecimento técnico.
- Escolha um local calmo e silencioso, certifique-se de que não haja interrupções durante o período de entrevista.
- Verifique sua conexão com a internet.
- A entrevista acontecerá via Microsoft Teams (chamada de vídeo) (link enviado por e-mail)
- Pedimos que entre no link 5 minutos antes do horário marcado.

Boa sorte!