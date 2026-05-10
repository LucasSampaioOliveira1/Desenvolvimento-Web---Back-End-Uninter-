# Baozi Store API

API REST desenvolvida para a atividade pratica de Desenvolvimento Web Back-End.

## Tecnologias
- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database (banco relacional em memoria)

## Estrutura MVC minima
- `model`
- `repository`
- `controller`

## Entidades
### Cliente
- id (Long)
- nome (String)
- clienteDesde (LocalDate)

### Produto
- id (Long)
- nome (String)
- preco (BigDecimal)
- estoque (Boolean)

### Pedido
- id (Long)
- clienteId (Long)
- produtoId (Long)
- quantidade (Integer)

## Endpoints obrigatorios
### Cliente
- `POST /clientes`
- `GET /clientes`
- `GET /clientes/{id}`
- `DELETE /clientes/{id}`

### Produto
- `POST /produtos`
- `GET /produtos`
- `GET /produtos/{id}`
- `DELETE /produtos/{id}`

### Pedido
- `POST /pedidos`
- `GET /pedidos`
- `GET /pedidos/{id}`
- `DELETE /pedidos/{id}`

## Como executar
1. Instale JDK 17+
2. Na raiz do projeto, execute:
   - `mvn spring-boot:run`
3. API disponivel em `http://localhost:8080`

## Exemplos JSON para Postman
### Criar cliente
```json
{
  "nome": "Lucas123456",
  "clienteDesde": "2026-05-10"
}
```

### Criar produto
```json
{
  "nome": "Baozi de Porco",
  "preco": 12.50,
  "estoque": true
}
```

### Criar pedido
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```