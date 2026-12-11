# 03. Regras de negócio

Este documento define as regras que determinam o funcionamento da plataforma, incluindo gerenciamento de pedidos, controle de estoque, clientes, estabelecimentos e notificações.

## 1. Gerenciamento de pedidos

- Todo pedido enviado pelo cliente deverá entrar inicialmente com o status **Pedido Agendado**.
- O atendente poderá alterar o status do pedido por meio do painel administrativo.
- Os status disponíveis serão:
  - Pedido Agendado;
  - Pedido Confirmado;
  - Pedido em Rota;
  - Pedido Entregue;
  - Pedido Negado.
- Pedidos que permanecerem por mais de 3 horas em **Pedido em Rota** serão automaticamente alterados para **Pedido Entregue**.
- Pedidos que permanecerem por 30 minutos em **Pedido Agendado** sem atendimento serão automaticamente negados.
- Quando um pedido for negado, o estoque reservado deverá ser restabelecido.
- O sistema deverá diferenciar negativas manuais de negativas automáticas por falta de atendimento.

## 2. Controle de estoque

O sistema trabalhará com dois controles independentes:

**Estoque disponível:**
- Representa a quantidade física disponível para venda.
- Será atualizado conforme vendas, reposições e ajustes realizados pelo estabelecimento.
- Não poderá apresentar valores negativos.

**Preparo pendente:**
- Funcionará como um contador separado do estoque disponível.
- Registrará a quantidade de produtos que ainda precisam ser preparados.
- Será visível somente para o contratante e os atendentes.

### Regras de comercialização

- O estoque será descontado no momento em que o pedido for solicitado.
- Caso a quantidade solicitada seja superior ao estoque disponível, o sistema aceitará o pedido integralmente, desde que a modalidade de preparo esteja habilitada, caso não, o pedido dará erro com uma mensagem explicativa.
- A quantidade disponível será descontada até chegar a zero, enquanto a quantidade restante será registrada como preparo pendente.
- Se a modalidade de preparo não estiver habilitada, o sistema não poderá aceitar uma quantidade superior à disponível.
- Um mesmo produto poderá permitir compra por quantidade e solicitação de preparo, desde que o contratante habilite ambas as modalidades.
- O sistema deverá impedir que solicitações simultâneas comprometam uma quantidade de estoque superior à disponível.
- Caso um pedido seja negado, as quantidades reservadas deverão ser devolvidas aos respectivos controles.

## 3. Cadastro e identificação de clientes

- O cliente deverá possuir cadastro para realizar pedidos.
- O cadastro utilizará número de celular e senha.
- As senhas deverão ser armazenadas de forma protegida, utilizando hash, nunca em texto puro.
- O cliente poderá utilizar suas credenciais para acessar a plataforma em compras futuras.

## 4. Configurações do estabelecimento

O contratante poderá:

- Pausar temporariamente o recebimento de pedidos.
- Reativar o recebimento quando desejar.
- Definir a própria taxa de entrega.
- Cadastrar e gerenciar produtos.
- Definir quais modalidades de comercialização estarão disponíveis para cada produto.
- Atualizar manualmente as quantidades em estoque.
- Zerar completamente a quantidade em estoque com o uso da senha do contratante

## 5. Notificações e lembretes

- O painel deverá notificar o estabelecimento quando um novo pedido for recebido.
- Enquanto existirem pedidos aguardando atendimento, o sistema exibirá lembretes na tela do atendente a cada 5 minutos.
- O sistema deverá emitir lembretes periódicos para incentivar a atualização do estoque.
- Os lembretes de estoque são necessários porque podem ocorrer vendas presenciais, vendas por WhatsApp e reposições durante o expediente.

## 6. Organização visual das comandas

O sistema utilizará identificação por cores para facilitar o acompanhamento dos pedidos.

Sugestão inicial:

- Amarelo: Pedido Agendado.
- Azul: Pedido Confirmado.
- Laranja: Pedido em Rota.
- Verde: Pedido Entregue.
- Vermelho: Pedido Negado.

As cores deverão ser consistentes em todo o painel administrativo.

Comandas no painel do contratante poderão usar cores predefinidas de acordar com a especie dos produtos solicitados. Por exemplo, terão o livre arbítrio de definir que produto 'A' referente aos doces possuam a cor rosa enquanto os produtos 'B' referente aos salgados possuam a cor azul.
