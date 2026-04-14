# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 14 de abril de 2026
Empresa: Abstergo Industries
Responsável: Anderson Castro

---

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Anderson Castro**. O objetivo do projeto foi elencar 3 serviços AWS com a finalidade de realizar diminuição de custos imediatos, otimizar a infraestrutura de TI e aumentar a escalabilidade operacional da organização.

---

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

---

### Etapa 1:

- **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud) com instâncias Spot
- **Foco da ferramenta:** Redução de custos com infraestrutura de computação
- **Descrição de caso de uso:**
  A Abstergo Industries mantinha servidores físicos on-premises para processar cargas de trabalho batch noturnas (geração de relatórios, processamento de dados de vendas e consolidação de estoques). Com a migração para instâncias EC2 Spot, que utilizam capacidade ociosa da AWS com desconto de até 90% em relação às instâncias On-Demand, foi possível executar essas rotinas de forma programada sem a necessidade de servidores dedicados. A economia estimada é de **R$ 18.000/mês** em comparação ao custo de manutenção e energia dos servidores físicos anteriores.

---

### Etapa 2:

- **Nome da ferramenta:** Amazon S3 (Simple Storage Service) com políticas de ciclo de vida (Lifecycle Policies)
- **Foco da ferramenta:** Otimização de custos de armazenamento de dados
- **Descrição de caso de uso:**
  A empresa acumulava grandes volumes de documentos fiscais, contratos e logs de sistema em um servidor de arquivos local com armazenamento SAN de alto custo. Com a implementação do Amazon S3, os arquivos ativos são armazenados na classe S3 Standard, enquanto documentos com mais de 90 dias são automaticamente migrados para **S3 Glacier Instant Retrieval** via Lifecycle Policy — reduzindo o custo de armazenamento desses dados em até 68%. Arquivos com mais de 365 dias são movidos para **S3 Glacier Deep Archive**, atingindo economia de até 95% em relação ao armazenamento local. A estimativa é de redução de **R$ 9.500/mês** em custos de storage.

---

### Etapa 3:

- **Nome da ferramenta:** AWS Lambda + Amazon RDS (com instâncias Reserved)
- **Foco da ferramenta:** Eliminação de servidores ociosos e otimização do banco de dados
- **Descrição de caso de uso:**
  Diversas APIs internas da Abstergo Industries rodavam em servidores dedicados que ficavam ociosos por até 70% do tempo. Com a refatoração dessas APIs para funções **AWS Lambda** (modelo serverless), a empresa passou a pagar apenas pelo tempo de execução efetivo das funções, sem custos com servidores permanentemente ligados. Paralelamente, o banco de dados principal foi migrado para **Amazon RDS MySQL** com instâncias Reserved de 1 ano, garantindo desconto de até 40% em relação ao preço sob demanda. A combinação das duas ações gerou economia estimada de **R$ 14.200/mês**.

---

## Conclusão

A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado:

- **Redução total estimada de custos:** ~**R$ 41.700/mês** (≈ R$ 500.400/ano)
- **Eliminação de infraestrutura física legada**, reduzindo riscos operacionais e custos de manutenção
- **Escalabilidade automática**, permitindo que a empresa cresça sem investimento imediato em hardware
- **Alta disponibilidade e resiliência**, com SLAs garantidos pela AWS

Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa, como a adoção de **AWS Cost Explorer** e **AWS Budgets** para monitoramento contínuo dos gastos, além da avaliação futura do **AWS Savings Plans** para otimização adicional.

---

## Anexos

- `01_inventario_servidores_on-premises.xlsx` — Levantamento dos servidores físicos substituídos
- `02_calculo_economia_EC2_Spot.pdf` — Memória de cálculo da economia com instâncias Spot
- `03_politica_lifecycle_S3.json` — Configuração das regras de ciclo de vida do Amazon S3
- `04_arquitetura_lambda_apis.png` — Diagrama da nova arquitetura serverless das APIs internas
- `05_contrato_RDS_Reserved_1ano.pdf` — Confirmação de contratação das instâncias RDS Reserved
- `06_relatorio_custos_antes_depois.xlsx` — Comparativo de custos antes e após a implementação

---

Assinatura do Responsável pelo Projeto:

**Anderson Castro**
Analista de Operações Sênior — Abstergo Industries
