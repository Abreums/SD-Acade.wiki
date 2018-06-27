# Dados Mestres - Clientes e Condições

## Cliente
- Vendas: escritório de vendas, moeda, região de vendas, grupo de preços,...
- Expedição: condição de expedição, centro fornecedor, zona, de transporte
- docs faturamento: classificação do IVA, 
- Funções do parceiro: recebedor fa mercadoria, recebedor da fatura, pagador
---
Address
- Dados para emissão de NF
---
Control DAta
- tax Number 1 - CNPJ
- TAX NUMBER 2 - CPF
- TAX NUMBER 3 INSCRIÇÃO ESTAUDAL
- TAX NUMBER 4 INSCRIÇÃO MUNICIPAL
- Determinação Substituição Tributária
- Determinação ICMS /IPI Exclusão
- Lei Fiscal
- Determinação de CFOP
---
@@ Funções de Parceiros
- Obrigatórios:
  - Emissor da ordem
  - recebedor da mercadoria
  - pagador
  - recebedor da fatura
- Outros
  - Pessoal
  - Agente de frete
  - Pessoas de contato
---
## Cópia dos dados na criação da OV
- Na criação da OV os dados dos clientes e produtos são copiados dos respecitivos registros para dentro da OV. Modificações nos cadastros dos clientes e produtos, não afetarão mais a OV.
---
## Info-record Cliente x Material
- Este registro não é obrigatório (é opcional)
- Permite a redefinição de algum atributo de material para um clientes específico.
  - ex.: descrição do material
---
## Dados Mestres de Condição
- Preços
  - Preços do maerial
  - Lista de preços específicas do cliente
- Sobretaxas/descontos
  - para cliente, material, grupo de preço, grupo de maerial, grupo cliente;maerial, grupo de cliente;mat, grupo de preços;guro
- Frete
 -incoterms de feret 1 + 2
- Impostos
 - IVA

Condições possuem validade e faixas. As faixas podem ou não ser obrigatórias.

---
## Mensagem de Saída
- Enviar informações para clientes
  - email
  - impressão
  - EDI
- Pode auxiliar na automação de processos
---
