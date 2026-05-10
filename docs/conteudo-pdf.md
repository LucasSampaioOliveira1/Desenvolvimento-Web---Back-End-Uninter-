# Conteudo para o PDF da Atividade Pratica

## 1. Descricao de uma situacao ficticia
A Baozi Store e uma pequena loja que vende paozinho chines.
Para melhorar a organizacao do negocio, foi criado um sistema simples para controlar clientes, produtos e pedidos.
Um cliente chamado **Lucas123456** realizou seu cadastro no sistema em 2026-05-10.
O produto vendido pela loja chama-se **Baozi de Porco** e e vendido por unidade, com preco de **R$ 12,50**.
Em um determinado momento, o cliente realizou um pedido de **3 unidades** do produto.
O sistema registra o cliente, o produto comprado e a quantidade solicitada, facilitando o controle da loja.

## 2. Diagrama de caso de uso
Use o arquivo `docs/diagrama-caso-uso.puml` para gerar a imagem do diagrama.
Ator principal: Usuario da API.
Casos de uso:
- Cadastrar Cliente
- Consultar Cliente por ID
- Listar Clientes
- Excluir Cliente
- Cadastrar Produto
- Consultar Produto por ID
- Listar Produtos
- Excluir Produto
- Registrar Pedido
- Consultar Pedido por ID
- Listar Pedidos
- Excluir Pedido

## 3. Especificacao da API desenvolvida
### Entidades criadas
- Cliente
- Produto
- Pedido

### Campos de cada entidade
- Cliente: id, nome, clienteDesde
- Produto: id, nome, preco, estoque
- Pedido: id, clienteId, produtoId, quantidade

### Endpoints implementados
- POST /clientes
- GET /clientes
- GET /clientes/{id}
- DELETE /clientes/{id}
- POST /produtos
- GET /produtos
- GET /produtos/{id}
- DELETE /produtos/{id}
- POST /pedidos
- GET /pedidos
- GET /pedidos/{id}
- DELETE /pedidos/{id}

## 4. Prints obrigatorios do Postman
Tire prints de:
- POST Cliente
- POST Produto
- POST Pedido
- GET geral de Cliente, Produto e Pedido
- GET por ID de Cliente, Produto e Pedido
- DELETE de Cliente, Produto e Pedido

Importante: os dados dos prints devem bater com a situacao ficticia acima.

## 5. Link do repositorio
Adicionar o link do GitHub com o codigo fonte do projeto.
Exemplo:
- https://github.com/seu-usuario/baozi-store-api