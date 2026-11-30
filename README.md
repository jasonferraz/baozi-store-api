# API REST - Baozi Store

**Aluno:** Jason Ferraz — **RU:** 5289043  
**Cidade/Estado:** Curitiba – Paraná  
**Repositório:** https://github.com/jasonferraz

## Tecnologias Utilizadas
- Java 17
- Spring Boot 3.3.0
- Spring Web (API REST)
- Spring Data JPA
- Banco de Dados Relacional H2 (persistência em arquivo `./data/baozistore`)
- Postman (testes e coleção incluída em `postman/Baozi_Store_Postman_Collection.json`)

## Estrutura de Pacotes
- `com.baozistore.api.model`: `Cliente`, `Produto`, `Pedido`
- `com.baozistore.api.repository`: `ClienteRepository`, `ProdutoRepository`, `PedidoRepository`
- `com.baozistore.api.controller`: `ClienteController`, `ProdutoController`, `PedidoController`

## Como Executar
1. Importe o projeto como **Existing Maven Project** no Eclipse/IntelliJ/VS Code.
2. Execute a classe `BaoziStoreApplication.java`.
3. A API estará disponível em `http://localhost:8080`.
4. Console do banco H2: `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:file:./data/baozistore`, User: `sa`, Password: `senha123`).
5. Importe `postman/Baozi_Store_Postman_Collection.json` no Postman e execute os endpoints na ordem.
