## Dados mestres
- dados mestres de clientes
- dados mestres de materiais
- info-record cliente-material (permite o cadastramento de dados específicos para um cliente. e.: descrição do material muda para cliente específico, etc)
- dados mestres de saída
- dados mestres da condição (preços, descontos, adicionais, fretes, impostos)
---
## Material
- Dados mestres de materiais
- transação: mm01 (cria dados mestres de materiais)
  - Visão de dados básicos (número do material, setor de atividade, descrição, peso, volume, grupo de mercadorias)
  - Visão de dados espećificos para compras
  - Visão de dados específicos para vendas (unidade comercial de vendas específico)
    - Exemplo:
      - canal atacado => unidade de venda: engradado
      - canal varejo => unidade de venda: garra    fa
    - Organização de Vendas 1:
      - Centro fornecedor, grupo de mercadorias, classificação fiscal, etc.
    - Org Vendas 2
      - Grupo de mercadorias, grupo de bônus, hierarquia de produtos, etc
  - Visão de dados específicos para Centros
  - Texto de Vendas: são apresentados conforme condições já no cadastro da Ordem de Venda
---
### Material - Accounting 1
- NCM - Normas Comerciais do Mercosul
- Categoria do CFOP: código que especifica a categoria do material para determinar o CFOP do material, que determinará as implicações tributações
### Material - ACcounting 2
- Material Usage: 0-resale, 1-insdtrialisation, 3-consumption, 3asset
- Material origin: 1-foreign imported directly, 2-foreign acquired nationality, 0-National
- produced in-house - produzido no Brasil
---
## Material - Expansção por Organização de Vendas
- Aba 1
  - Unidade de comercialização é definida da expanção do material na Organização de Vendas dos Dados Mestres
    - Exemplo: comercializado em unidade diferente (caixa ao invés de garrafa)
- Aba 2
  - bonus
  - grupo
