## Documentos de Venda

O fluxo mais básico de documentos de vendas é:

- Pré-Venda
  - (Contato => não há documento de contato)
  - Solicitação de Cotação
  - Contrato + Cotação  / Programação de Acordo
- Ordem de Venda
  - Ordem

- Expedição / Remessa
  - Entrega ---- Saída de mercadoria
  - Ordem de Transporte + Expedição   
---

- Faturamento
  - Documento de faturamento


Todos os documentos acima geram movimentações de materiais e/ou planejamento da produção).   

---
 
### Execução de Processos de Vendas

- Contatos e ativiades são doc para o suporte de vendas e pré-vendas.   
- Solicitações de cotação, cotações, contratos, programs de remessas e ordens padrão são exemplos de tipos de doc de vendas.   
- Entregas, necessidades de transporte e expedições são 
- O doc de saída de mercadorias contém modificaçẽos que envolvem estoques
- O documento de faturamento é a base para o faturamento e os docume conábeis relevantes.  

- O SAP é um sistema integrado, preicsa avisar o FI que houve a baixa 
---   
## Fluxo de Vendas   
1. Order Padrão => documento   
   - Doc:
     - Ordem Padrão: 6839
       - Remessa: 80002832
       - Ordem de transporte WMS 282
       - FM fornecimento de mercadorias 4900001537
         - Fatura 90005371
         - Doc contábil
2. Entrega   
3. Doc Faturamento   
4. Doc Contábil   
---
### comandos SAP   
- VA01 - cria     
- VA02 - ALTERA      
- VA03 -      
---
## Estrutura dos documentos
- Ordem
  - Ordem Cabeçário
  - Item 1
    - Divisão de remessa (contém a data de entrega do item)
  - Item 2
    - Divisão de remessa 1
    - Divisão de remessa 2
- Entrega
  - Ordem Cabeçário
    - Item 1
    - Item 2
O doc de Entrega não referencia a Divisão de remessa.   
O documento subsequente referencia os itens do documento anterior.  
---
## Estrutura dos documentos   
- Ordem Padrão
  - Emissor da ordem: 2387
  - Recebedor da mercadoria: 4876
  - Itens
    - Item  Material Qtde
    - 10    1400-100  20UN   
      - 1   01-nov 20PC
    - 20    1400-200   50UN
      - 1   01-nov 20PC
      - 2   01-jan 30PC
---
## Pré-vendas -> Vendas
Cotação 1(cliente 1)  + Cotação 2(cliente 2)     
        -   __funil__   
 - Ordem 1
 - OR 6732 -> Confirmação da ordem   
    
As contações podem ter itens de mesmo id... ao gerar a ordem o sistema vai gerar uma linha na ordem para cada item da cada cotação, mesmo que tenham mesmo id. O sistema não agrupa os itens.
     
Após a geração da Ordem de venda, o sistema poderá gerar "mensagens de saída" (ex.: emails,impressão.) para comunicar a geração do documento.     

---
## Expedição -> Depósito
- Entrega 1 (recebedor da mercadoria 1)
  - gera
- Ordem de Transporte 1 (OR 327) => msg (lista de picking)
   
ou    
   
- Entrega 2 (recebedor da mercadoria 2)
  - gera
- OR 413
- OR 417
--- 
## Expedição -> Faturamento
...
---
## Faturamento
Atualiza:
- Conta de crédito do cliente
- Sistema de informação de vendas (relatórios)
- Ordem do cliente + Entrega
- Documento contábil
- Análise de resultados (COPA)
- Nota Fiscal (Brasil)
---
