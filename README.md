# 🚴 AdventureWorks Sales Analytics | SQL Server & Power BI

## 📌 Sobre o Projeto

Projeto de Business Intelligence desenvolvido com a base de dados AdventureWorksDW2014, utilizando SQL Server para preparação dos dados e Power BI para construção do dashboard.

O objetivo foi transformar dados transacionais em informações estratégicas, permitindo analisar desempenho de vendas, lucratividade e perfil dos clientes.

---

## 🎯 Objetivo

Responder questões de negócio como:

- Qual é a receita total da empresa?
- Qual é o lucro gerado pelas vendas?
- Quais países possuem melhor desempenho?
- Quais categorias vendem mais?
- Como está distribuída a base de clientes?

---

## 🧠 Raciocínio Analítico

A tabela **FactInternetSales** foi utilizada como fonte principal das vendas.

Como informações como categoria de produto, país e dados dos clientes estavam distribuídas em diferentes dimensões, foi necessário construir relacionamentos entre as tabelas para consolidar a análise.

### Relacionamentos utilizados

```text
FactInternetSales
    ↓
DimProduct
    ↓
DimProductSubcategory
    ↓
DimProductCategory
```

Utilizado para obter a categoria dos produtos.

```text
FactInternetSales
    ↓
DimCustomer
    ↓
DimGeography
```

Utilizado para identificar clientes, gênero e país.

Após o mapeamento das tabelas, criei uma View SQL consolidando todas as informações necessárias para consumo no Power BI, incluindo o cálculo do lucro por venda.

---

## 📊 Indicadores Desenvolvidos

### Visão Geral

- Receita Total
- Quantidade Vendida
- Total de Clientes
- Total de Categorias
- Receita x Lucro por Mês
- Lucro por País
- Margem de Lucro

### Clientes

- Clientes por País
- Clientes por Gênero
- Vendas por Categoria
- Distribuição Geográfica dos Clientes

---

## 📈 Principais Insights

- Crescimento consistente das vendas ao longo do período analisado.
- Estados Unidos concentraram a maior parcela do lucro.
- Accessories foi a categoria com maior volume de vendas.
- Distribuição equilibrada entre clientes masculinos e femininos.
- Forte concentração da base de clientes nos Estados Unidos e Austrália.

---

## 🛠 Tecnologias

- SQL Server
- SQL
- Power BI
- DAX
- Data Modeling
- Business Intelligence

---

## 📷 Dashboard

### Capa

![Dashboard Geral](images/capa.png)

### Visão Geral

![Dashboard Geral](images/dashboard-geral.png)

### Clientes

![Dashboard Clientes](images/dashboard-clientes.png)