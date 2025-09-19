# Projeto Conceitual de Banco de Dados – E-commerce

Este repositório apresenta o **modelo conceitual** de um banco de dados para um sistema de **E-commerce**, conforme o diagrama ER (Entidade-Relacionamento) representado na imagem incluída no repositório.

---

## 📌 Objetivo
O objetivo do projeto é estruturar de forma clara e organizada as entidades e relacionamentos necessários para gerenciar:
- **Clientes (Pessoa Física ou Jurídica)**
- **Produtos** e seus **Fornecedores/Vendedores**
- **Pedidos**, **Pagamentos** e **Entregas**
- **Estoque** e disponibilidade de itens

---

## 🗂️ Entidades Principais

### 1. Cliente
- Representa o comprador, podendo ser **Pessoa Física** ou **Pessoa Jurídica**.  
- Armazena dados como **nome**, **identificação (CPF/CNPJ)** e **endereço**.

### 2. Produto
- Contém informações de **categoria**, **descrição** e **valor**.
- Pode ser disponibilizado tanto por **Fornecedores** quanto por **Terceiros/Vendedores**.

### 3. Fornecedor
- Cadastro de fornecedores oficiais.
- Registra **razão social** e **CNPJ**.

### 4. Terceiro/Vendedor
- Vendedores parceiros que ofertam produtos na plataforma.
- Inclui dados de **razão social** e **local**.

### 5. Pedido
- Representa a compra do cliente.
- Contém **status**, **descrição**, **frete** e **entrega**.

### 6. Pagamento
- Registra a forma de pagamento do pedido, como **tipo**, **número do cartão** e **código de segurança**.

### 7. Entrega
- Armazena o **status da entrega** e **código de rastreio**.

### 8. Estoque
- Controla a quantidade de produtos disponíveis em diferentes locais.

---

## 🔗 Relacionamentos
- **Cliente** realiza **Pedidos** (1:N).
- Cada **Pedido** possui um ou mais **Produtos** (N:M) com registro da **quantidade**.
- **Pagamento** está associado a um **Cliente** (1:N).
- **Entrega** relaciona-se a um **Pedido** (1:1).
- **Produto** é disponibilizado por **Fornecedor** ou **Terceiro/Vendedor** (N:M).
- **Produto** também é vinculado a **Estoque** (N:M) para controle de disponibilidade.

---

## 🏗️ Benefícios do Modelo
- **Escalabilidade:** Suporte a múltiplos fornecedores e vendedores.
- **Flexibilidade:** Permite cadastrar clientes de diferentes naturezas (física/jurídica).
- **Rastreabilidade:** Controle completo do fluxo de pedido, pagamento e entrega.
- **Gestão de Estoque:** Monitoramento de produtos em diferentes locais de armazenamento.

---

## 📷 Diagrama
O diagrama conceitual completo está disponível na imagem:

<img width="959" height="1248" alt="Projeto Conceitual BD - Ecommerce" src="https://github.com/user-attachments/assets/a06f7932-227c-4b81-a436-261815e07fe0" />

---

**Autor:** Wesley Calsonari Nogueira  
**Licença:** MIT
