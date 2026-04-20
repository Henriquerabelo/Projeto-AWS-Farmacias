# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 24 de Maio de 2024  
**Empresa:** Abstergo Industries  
**Responsável:** Carlos Henrique L Rabelo 

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Carlos Henrique L Rabelo**. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar a diminuição de custos operacionais e de infraestrutura imediatos, otimizando o uso de recursos em nuvem.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, focadas em computação, armazenamento e monitoramento financeiro.

### Etapa 1: Otimização de Instâncias
* **Nome da ferramenta:** **AWS Instance Scheduler**
* **Foco da ferramenta:** Automação de paragem/início de recursos.
* **Descrição de caso de uso:** Implementado para configurar horários de funcionamento automáticos para instâncias de EC2 e bases de dados RDS utilizados pelas equipas de desenvolvimento. Como os ambientes de teste não precisam de estar ativos 24/7, as instâncias são desligadas fora do horário comercial (18h às 08h) e nos fins de semana, gerando uma economia estimada de até **70%** nesses recursos específicos.

### Etapa 2: Gerenciamento de Ciclo de Vida de Dados
* **Nome da ferramenta:** **Amazon S3 Lifecycle Policies**
* **Foco da ferramenta:** Gestão inteligente de armazenamento.
* **Descrição de caso de uso:** Configuração de regras para mover automaticamente ficheiros de logs e backups antigos da classe *S3 Standard* para *S3 Glacier Instant Retrieval* após 30 dias. Isto reduz drasticamente o custo por GB armazenado, garantindo que dados raramente acedidos não consumam o orçamento de armazenamento de alta performance.

### Etapa 3: Governança e Alertas Financeiros
* **Nome da ferramenta:** **AWS Budgets**
* **Foco da ferramenta:** Controlo e visibilidade de gastos.
* **Descrição de caso de uso:** Criação de orçamentos personalizados que enviam alertas automáticos via e-mail e Slack sempre que a previsão de gastos ou o gasto atual excede 80% do limite estabelecido. Isto evita "surpresas" na fatura ao final do mês, permitindo que a equipa de infraestrutura aja rapidamente caso haja um pico de consumo inesperado.

---

## Conclusão
A implementação das ferramentas na empresa **Abstergo Industries** tem como esperado a **redução imediata do desperdício de recursos computacionais e a previsibilidade total dos gastos mensais**. Com a automação de paragem e a transição de camadas de storage, espera-se uma queda significativa nos custos operacionais fixos, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como instâncias *Spot*, para processos de processamento em lote.

## Anexos

1. Planilha de previsão de economia mensal (ROI).


**Assinatura do Responsável pelo Projeto:**

*Carlos Henrique L Rabelo*
