# Relatório Técnico: Otimização da Distribuição Farmacêutica com AWS

## Introdução

Este relatório apresenta uma proposta de otimização para a operação de distribuição de medicamentos em uma rede farmacêutica com múltiplas filiais. O objetivo é reduzir custos operacionais, garantir consistência nas informações entre unidades e melhorar a eficiência logística utilizando soluções da Amazon Web Services (AWS).

## Descrição do Projeto

A operação farmacêutica envolve o gerenciamento de estoque, rastreamento de pedidos, sincronização de dados entre filiais e análise de desempenho. A proposta é integrar três ferramentas AWS que atuam de forma complementar para atender esses desafios, com foco em escalabilidade, segurança e redução de custos.

## Etapas e Ferramentas Selecionadas

### 1. **AWS IoT Core**
- **Descritivo**: Permite conectar sensores e dispositivos de rastreamento nos veículos e centros de distribuição para monitorar em tempo real a localização, temperatura e integridade dos medicamentos.
- **Custo Médio**: Aproximadamente $1 por milhão de mensagens publicadas ou entregues.
- **Foco da Ferramenta**: Monitoramento logístico e rastreabilidade de medicamentos.

### 2. **Amazon DynamoDB**
- **Descritivo**: Banco de dados NoSQL altamente escalável e de baixa latência, ideal para manter registros de estoque, pedidos e sincronização de dados entre filiais.
- **Custo Médio**: Cerca de $1.25 por milhão de leituras e $1.25 por milhão de gravações (modo sob demanda).
- **Foco da Ferramenta**: Consistência de dados e alta disponibilidade entre filiais.

### 3. **AWS Lambda**
- **Descritivo**: Serviço de computação sem servidor que executa código em resposta a eventos, como atualizações de estoque ou pedidos realizados, sem necessidade de gerenciar servidores.
- **Custo Médio**: $0.20 por milhão de solicitações + tempo de execução (ex: $0.00001667 por GB-segundo).
- **Foco da Ferramenta**: Automatização de processos e redução de custos com infraestrutura.

## Conclusão

A combinação de AWS IoT Core, Amazon DynamoDB e AWS Lambda oferece uma solução robusta e escalável para otimizar a operação farmacêutica. Com essas ferramentas, é possível reduzir custos com servidores, melhorar a rastreabilidade dos medicamentos e garantir que todas as filiais operem com dados atualizados e consistentes.

## Resultados Esperados

- Redução de até 30% nos custos operacionais com infraestrutura.
- Melhoria na rastreabilidade e segurança dos medicamentos.
- Sincronização em tempo real entre filiais.
- Maior agilidade na tomada de decisões com dados confiáveis.

## Anexos

- [Documentação AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)
- [Documentação Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Documentação AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
