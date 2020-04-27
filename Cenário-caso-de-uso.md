https://drive.google.com/open?id=1Gp33skAUc0vmIeFDwdLNqUHxijy8jjxd

Imagem do diagrama de classes, dicionario será adicionado aqui

Dicionário do modelo:

 Cadastro: Cliente efetua cadastro via telefone ou online, assim contendo suas informações para quando for efetuar o pedido por qualquer dos canais

Cliente: No cliente é uma agregação do cadastro pois, todas as informações passadas no momento do cadastro são buscadas quando cliente deseja efetuar o pedido, onde também é possível manter histórico de todos seus pedidos anteriores

Produto: Produto é cadastrado contendo cada um, um código único evitando a criação do mesmo produto já existente, e não conflitantes, esta associado ao pedido pois faz parte quando selecionado do pedido efetuado pelo cliente

Pedido: O pedido é efetuado pelo cliente, após reconhecimento de seu cadastro no sistema, cada pedido contem o número do produto pedido, valor, quantidade do produto e número do pedido único criado pelo sistema para que se associe ao histórico do cliente

Pagamento: É dependente do pedido para que faça parte, pois sem pedido não é possível se gerar uma forma de pagamento a ser efetuada pelo cliente, assim podendo ser escolhida a forma de pagamento, se presencial ou no ato da entrega em domicilio 
