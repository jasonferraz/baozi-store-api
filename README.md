# 🥟 API REST — Baozi Store

## 📌 Descrição do Projeto
A **Baozi Store** é uma pequena loja especializada na venda de pão chinês (*baozi*). Esta API REST foi desenvolvida para informatizar o controle básico de operações da loja, permitindo o gerenciamento simples de **Clientes**, **Produtos** e **Pedidos**.

> **Nota:** Projeto desenvolvido como atividade prática para a disciplina de **Desenvolvimento Web Back-End** — Centro Universitário Internacional **UNINTER**.

---

## 🛠️ Tecnologias Utilizadas
* **Java 17**
* **Spring Boot 3.3.0** (Spring Web & Spring Data JPA)
* **Banco de Dados Relacional H2** (persistência em arquivo `./data/baozistore`)
* **Maven** (gerenciamento de dependências e build)
* **Postman** (testes e validação dos endpoints, com coleção incluída em `postman/Baozi_Store_Postman_Collection.json`)

---

## 🗂️ Arquitetura e Estrutura de Pacotes
O projeto segue o padrão arquitetural **MVC** do Spring:

* `com.baozistore.api.model`: `Cliente`, `Produto`, `Pedido`
* `com.baozistore.api.repository`: `ClienteRepository`, `ProdutoRepository`, `PedidoRepository`
* `com.baozistore.api.controller`: `ClienteController`, `ProdutoController`, `PedidoController`
* `com.baozistore.api`: `BaoziStoreApplication.java`

---

## 🚀 Endpoints da API (JSON)

### 🧑 Clientes (`/clientes`)
* `POST /clientes` — Cadastra um novo cliente
* `GET /clientes` — Lista todos os clientes cadastrados
* `GET /clientes/{id}` — Consulta um cliente específico pelo ID
* `PUT /clientes/{id}` — Atualiza os dados de um cliente pelo ID
* `DELETE /clientes/{id}` — Remove um cliente pelo ID

### 🥟 Produtos (`/produtos`)
* `POST /produtos` — Cadastra um novo produto
* `GET /produtos` — Lista todos os produtos cadastrados
* `GET /produtos/{id}` — Consulta um produto específico pelo ID
* `PUT /produtos/{id}` — Atualiza os dados de um produto pelo ID
* `DELETE /produtos/{id}` — Remove um produto pelo ID

### 🛍️ Pedidos (`/pedidos`)
* `POST /pedidos` — Registra um novo pedido (recebe `clienteId`, `produtoId` e `quantidade`)
* `GET /pedidos` — Lista todos os pedidos registrados
* `GET /pedidos/{id}` — Consulta um pedido específico pelo ID
* `PUT /pedidos/{id}` — Atualiza os dados de um pedido pelo ID
* `DELETE /pedidos/{id}` — Remove um pedido pelo ID

---

## ⚙️ Como Configurar e Executar

1. **Pré-requisitos:** Ter o **Java 17+** instalado na máquina.
2. **Clonar o repositório:**
   ```bash
   git clone [https://github.com/jasonferraz/baozi-store-api.git](https://github.com/jasonferraz/baozi-store-api.git)
