# Aula 1

## Agenda

### Semana 1

### Semana 2

### Semana 3

### Semana 4 e 5
- Expedição - Tipos de documentos
- Overview WM
- Integração com WM
- Transportation
- Faturamento

### Semana 6, 7 e 8
- Tipos de Condição
- Sequência de Acesso
- Esquema de Preço
- Localização Brasil

---

## SAP-ECC  
-  ABAP/4   
   
PP - Production   
MM - Material mgt   
QM - Quality mgt   
SD - Sales & Distribution   
    
FI - Financials   
CO - Controling (custos de material)   
AM - Contab Imobilizaddo   
    
PS - Project Mgt   
    
HR - Human Resources   
PM - Plan Maintanance (manutenção de máquinas e frotas)   
   
WF - Workflow   
IS - Industry Solutions (customizações para nichos de indústria: oil&gas, agro, automotiva, retail, AFS (Apearal and Fation Solution, ex. Hering))   
   
---

## SAP Evolution

SAP ERP   
Conceito R/3   
All in One   
User Interface   
SAP Hanna   
Evolução de Hardware    
Performance   
SAP S/4HANA   
Simplificação   
Amigável   
UX   
SAP Fiori   
   
---

## SAP Fiori

Nova tecnologia para interface UX
    
---

## Estrutura Organizacional

- Empresa - nome, moeda, etc
- Área de Vendas
  - Organização de Vendas
  - Canal de Distribuição
  - Setor de Atividade
- Centro - local logístico da mercadoria
- Depósito - dentro do centro, onde as mercadorias são guardadas
- Local de Expedição - dentro do centro, onde as mercadorias são expedidas

Alguns documentos podem demandar todos ou parte das informações.   
Exemplo, uma Ordem de Venda demanda o Centro (de onde sai o produto), mas não necessariamente o Local de Expedição (dentro do centro como sai o produto).   

---

### Empresa

- Entidade Legal e unidade contábil independente
- No nível de empresa você cria:
- Balanços exigidos por lei
- Demonstração de Resultados
- Brasil
  - Na empresa definimos a raiz do CNPJ

---

### Organização de Vendas

- Distribuir mercadorias e serviços
- Negociar condições de vendas
- Ser responsável pelo produto e pretensões de ressarcimento

---

### Canal de Distribuição

É o meio que os materias de vendas chegam ao cliente.     
Representa uma estratégia de distribuição de mercadorias e/ou serviços a seus clientes.      
Ex.; Atacado, Varejo, Internet, eCommerce.   

---

### Setor de Atividades

Representa uma linha de produtos    

---

### Áreas de Vendas

Exemplo:
 
Org Vendas: Tial, PifPaf
Canal de Distriuição: Atacado, Varejo     (Armazenagem, Institucional, Integrados, MercExterno, Redes, Revenda Secos, Terceiros, Varejo)
Setor de Atividade (Divisão no C4C): sucos, embutidos, massas     (AL, AR, OU, 01)

Obs.: Escritório de Vendas e Equipe de Vendas são atributos do Cliente

---

#### Dica: certificação!

Uma empresa pode ter muitas Organizações de Vendas.    
Uma Organização de Vendas só pode estar ligada a uma Empresa.   

---

### Centro

Dentro do processo de vendas, o centro é chamado de “Centro Fornecedor”   

- Unidade física onde estão as mercadorias para serem comercializadas.
  - No Brasil (4 dígitos finais do CNPJ - filial)
- Um Centro pode fornecer várias áreas de vendas
- Um Centro só pode estar ligado a uma única empresa.

---

### Depósito

Área física dentro do centro para armazenagem dos materiais.   

---

### Local de Expedição

- Controla as atividades da expedição. 
- Unidade responsável por processar um local de expedição
- Ex.: Rampa Rodoviária, Rampa Ferroviária

---

### Exemplo de Estrutura Organizacional

- Empresa 1000
  - Organização de Vendas 1000 Frankfurt
    - 12 Revendedor
      - 02 Motos
    - 14 Serviços
      - 08 Serviços
  - Organização de vendas 1020 Berlin
- Empresa 3000
  - Organização de Vendas 1300 Munich

---










