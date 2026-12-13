# Requisitos do Sistema

## 1. Introdução

Este documento apresenta os requisitos funcionais e não funcionais da nossa plataforma de pedidos online destinada a pequenos estabelecimentos comerciais.

## 2. Requisitos funcionais (RF)

### 2.1. Gerenciamento de estabelecimentos

- RF01: O sistema deve permitir o cadastro de estabelecimentos.
- RF02: Cada estabelecimento deve possuir uma página pública individual.
- RF03: O responsável poderá personalizar o nome e a imagem do estabelecimento.
- RF04: Cada estabelecimento deverá possuir acesso exclusivo ao seu painel administrativo.

### 2.2. Gerenciamento de produtos

- RF06: O estabelecimento poderá cadastrar produtos.
- RF07: O estabelecimento poderá editar e excluir produtos.
- RF08: Cada produto deverá possuir nome, descrição, preço, imagem e quantidade disponível.
- RF09: O estabelecimento poderá organizar produtos em categorias.
- RF10: O estabelecimento poderá alterar a disponibilidade de um produto.
- RF11: O sistema deverá atualizar automaticamente o estoque após a realização de um pedido válido.

### 2.3. Experiência do cliente

- RF12: O cliente poderá acessar a página pública do estabelecimento.
- RF13: O cliente poderá visualizar os produtos disponíveis.
- RF14: O cliente poderá adicionar e remover produtos do carrinho.
- RF15: O cliente poderá alterar a quantidade dos produtos no carrinho.
- RF16: O sistema deverá calcular automaticamente o valor total da compra.
- RF17: O cliente deverá informar seus dados pessoais antes de finalizar o primeiro pedido.
- RF18: O sistema poderá recuperar os dados de clientes já cadastrados.
- RF19: O cliente poderá escolher entre entrega e retirada no estabelecimento.
- RF20: O cliente deverá selecionar uma forma de pagamento para especificar na comanda.
- RF21: Caso escolha dinheiro, o cliente poderá informar se precisa de troco e para qual valor, assim o entregador do estabelecimento conseguirá realizar o processo de compra com facilidade.
- RF22: O sistema deverá permitir a finalização do pedido.

### 2.4. Gerenciamento de pedidos

- RF23: O sistema deverá registrar os pedidos realizados.
- RF24: O estabelecimento deverá receber os novos pedidos em seu painel administrativo.
- RF25: O estabelecimento poderá visualizar os detalhes de cada pedido.
- RF26: O estabelecimento poderá atualizar o status dos pedidos.
- RF27: O sistema deverá manter um histórico de pedidos.
- RF28: O sistema deverá identificar o estabelecimento responsável por cada pedido.

### 2.5. Integração com WhatsApp

- RF29: O sistema deverá permitir que o estabelecimento habilite ou desabilite o envio de pedidos pelo WhatsApp.
- RF30: Quando habilitado, o sistema deverá disponibilizar uma mensagem preenchida com o resumo do pedido para envio pelo WhatsApp.

### 2.6. Notificações

- RF31: O sistema deverá notificar o estabelecimento quando receber um novo pedido.
- RF32: O estabelecimento deverá conseguir visualizar os pedidos recebidos sem precisar atualizar manualmente a página.

### 2.7. Relatórios

- RF33: O sistema deverá apresentar a quantidade de pedidos realizados.
- RF34: O sistema deverá apresentar o faturamento por período.
- RF35: O sistema deverá permitir consultar o histórico de vendas.

## 3. Requisitos não funcionais (RNF)

- RNF01: A aplicação deverá possuir interface responsiva, adaptável a celulares e computadores.
- RNF02: O sistema deverá utilizar autenticação para proteger os painéis administrativos.
- RNF03: Os dados de cada estabelecimento deverão permanecer isolados dos demais.
- RNF04: O sistema deverá utilizar banco de dados para armazenamento persistente.
- RNF05: O sistema deverá validar informações fornecidas pelos usuários.
- RNF06: O sistema deverá impedir pedidos com quantidades superiores ao estoque disponível.
- RNF07: A interface deverá ser intuitiva e de fácil utilização.
- RNF08: O código deverá ser organizado em módulos, facilitando manutenção e expansão.
- RNF09: O sistema deverá possuir testes automatizados para suas funcionalidades principais.
- RNF10: O sistema deverá proteger informações pessoais e credenciais dos usuários.

## 4. Restrições do projeto

- O backend será desenvolvido em Python.
- O framework web previsto é Django.
- O banco de dados inicial será SQLite, podendo ser substituído futuramente.
- O sistema não realizará processamento direto de pagamentos na primeira versão.
- O sistema não será responsável pelo gerenciamento de entregadores.
- A personalização das páginas será limitada ao nome e à imagem do estabelecimento.

## 5. Fora do escopo inicial

As seguintes funcionalidades não fazem parte da primeira versão:

- Aplicativo Android ou iOS próprio.
- Integração direta com instituições bancárias.
- Processamento de pagamentos online.
- Personalização avançada das páginas.
- Emissão de notas fiscais.
- Controle contábil.

## 6. Observações

Os requisitos poderão ser modificados conforme o desenvolvimento avançar e novas necessidades forem identificadas.
