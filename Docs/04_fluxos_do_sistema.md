# 04. Fluxos do sistema

Este documento descreve os principais fluxos de utilização da plataforma, apresentando as ações realizadas pelos diferentes usuários e as respostas esperadas do sistema.

O objetivo é documentar como as funcionalidades deverão se comportar durante a utilização, servindo como referência para a implementação.

---

# 1. Fluxo do cliente

## 1.1. Acesso à plataforma

O cliente poderá acessar a plataforma de duas maneiras:

- Por meio de um link direto para a página de determinado estabelecimento.
- Pela página de exploração, onde poderá pesquisar e encontrar estabelecimentos publicados na plataforma.

O cliente poderá navegar livremente pelos estabelecimentos disponíveis e visualizar seus produtos sem precisar de cadastro ou autenticação.

Estabelecimentos ainda não publicados ou retirados do ar pelo administrador da plataforma não estarão disponíveis para acesso público.

## 1.2. Cadastro e autenticação

- O cadastro poderá ser realizado antes de iniciar uma compra.
- Caso o cliente não possua cadastro, poderá navegar normalmente pela plataforma.
- A autenticação será obrigatória ao pressionar o botão de compra e prosseguir com a finalização do pedido.
- O acesso à conta será realizado por meio de número de celular e senha.
- O cliente poderá realizar o cadastro durante a finalização da compra.


## 1.3. Escolha de produtos

1. O cliente acessa a página de um estabelecimento.
2. Visualiza o catálogo de produtos.
3. Navega pelas categorias disponíveis.
4. Seleciona os produtos desejados.
5. Define as quantidades.
6. Adiciona os produtos ao carrinho.
7. O sistema apresenta os itens selecionados, as quantidades e o valor parcial.

O catálogo poderá apresentar uma seção padrão de produtos recentes e categorias personalizadas pelo estabelecimento.

## 1.4. Finalização do pedido

1. O cliente seleciona a opção de compra.
2. Caso ainda não esteja autenticado, deverá realizar login ou cadastro.
3. Escolhe entre entrega e retirada no estabelecimento, conforme as modalidades disponíveis.
4. Informa os dados necessários para a modalidade escolhida.
5. Caso escolha entrega, informa seu endereço e bairro.
6. O sistema identifica a taxa de entrega cadastrada para a região, quando disponível.
7. Seleciona a forma de pagamento.
8. Caso escolha dinheiro, informa se precisará de troco e o valor necessário.
9. Revisa os produtos, quantidades e valores.
10. Confirma o pedido.

### Formas de pagamento

Na primeira versão, serão disponibilizadas as seguintes opções:

- Dinheiro.
- Pix.
- Cartão de débito.
- Cartão de crédito.

A plataforma apenas registrará a forma de pagamento escolhida. Não haverá processamento de pagamentos ou integração financeira nesta versão.

### Taxas de entrega

Quando o bairro estiver cadastrado pelo estabelecimento, o sistema apresentará a taxa correspondente.

Caso o cliente selecione a opção **Bairro não listado**:

- Poderá finalizar o pedido normalmente.
- A taxa de entrega não será incluída no valor da comanda.
- O cliente será informado de que haverá uma cobrança adicional.
- O estabelecimento combinará o valor diretamente com o cliente.

O sistema deverá apresentar um aviso antes da confirmação:

> Seu bairro não está na nossa lista de entregas. Você poderá finalizar seu pedido normalmente, mas haverá uma taxa adicional de entrega, cujo valor será informado pelo estabelecimento posteriormente.

A taxa negociada será uma cobrança externa à plataforma e não fará parte do valor registrado na comanda.

## 1.5. Processamento e acompanhamento

Após a confirmação do pedido pelo cliente:

1. O sistema verifica a disponibilidade dos produtos.
2. Atualiza o estoque físico e o contador de preparação pendente, quando necessário.
3. Registra o pedido.
4. Gera a comanda com um número identificador.
5. O pedido aparece no painel do estabelecimento com o status inicial **Seu pedido foi enviado ao nosso atendente**.
6. O estabelecimento recebe uma notificação.
7. O cliente poderá acompanhar o pedido em uma área dedicada da plataforma.
8. As alterações de status realizadas pelo estabelecimento serão refletidas na área de acompanhamento do cliente.


## 1.6. Organização e histórico de pedidos

A área de acompanhamento será dividida em duas seções.

**Pedidos em andamento:**
- Seu pedido foi enviado ao nosso atendente.
- Pedido Confirmado.
- Pedido em Rota.
- Pedido Pronto para Retirada.

**Histórico:**
- Pedido Entregue.
- Pedido Negado.
- Pedido Cancelado.
- Pedido recusado automaticamente.

A movimentação entre as seções ocorrerá automaticamente conforme a alteração do status.

O cliente poderá consultar os detalhes dos pedidos anteriores por meio do histórico.

## 1.7. Solicitação de cancelamento

O cliente poderá solicitar o cancelamento de um pedido por meio da área de acompanhamento.

Ao selecionar a opção **Cancelar pedido**, o sistema apresentará uma caixa de diálogo com uma explicação e duas alternativas:

**Solicitar cancelamento**

Envia uma solicitação ao estabelecimento por meio da plataforma.

**Falar com atendente**

Abre diretamente uma conversa pelo WhatsApp do estabelecimento.

A mensagem apresentada deverá informar:

> Deseja cancelar seu pedido?
>
> Você pode solicitar o cancelamento pela plataforma ou conversar diretamente com nosso atendente pelo WhatsApp.
>
> Atenção: o cancelamento somente poderá ser realizado caso o preparo do pedido ainda não tenha sido iniciado. A confirmação depende da análise do estabelecimento.

Nenhuma das opções realizará o cancelamento automaticamente.

O cancelamento deverá ser analisado e registrado pelo atendente ou contratante.

---

# 2. Fluxo do atendente

O atendente terá acesso a um painel operacional vinculado ao estabelecimento em que trabalha.

Seu acesso será individual, utilizando credenciais próprias criadas pelo contratante.

O perfil terá permissões limitadas, permitindo o gerenciamento das atividades operacionais sem acesso às configurações administrativas e alterações de preços.

## 2.1. Painel do cardápio

O painel apresentará os produtos de maneira semelhante ao catálogo público, acrescentando ferramentas de gerenciamento.

- Cada produto terá controles para aumentar ou diminuir a quantidade disponível.
- As alterações realizadas ficarão pendentes até que o usuário pressione o botão **Atualizar**.
- Após a atualização, o sistema registrará a data e o horário da modificação.
- Os produtos atualizados poderão ser destacados no catálogo público conforme a ordem de atualização.
- O catálogo poderá apresentar uma seção específica chamada **Recentes** ou **Recentemente atualizados**.

O objetivo é facilitar a atualização do estoque e manter as informações do catálogo atualizadas.

## 2.2. Acesso rápido aos novos pedidos

Na parte superior do painel haverá uma seção dedicada aos pedidos recém-recebidos.

Por meio dela, o atendente poderá:

- Visualizar informações resumidas do pedido.
- Consultar os principais produtos e quantidades.
- Confirmar o pedido.
- Negar o pedido.

Um botão permitirá acessar o painel completo de gerenciamento de pedidos.

## 2.3. Central de notificações

O painel terá um ícone dedicado às notificações, permitindo consultar os avisos recebidos.

Serão utilizados dois alertas sonoros distintos:

- **Som A:** notificação de novo pedido aguardando confirmação.
- **Som B:** lembrete periódico para atualização do cardápio e do estoque.

Também haverá lembretes periódicos enquanto existirem pedidos aguardando atendimento.

As notificações ficarão registradas na central para consulta posterior.

### Frequência dos lembretes

- Pedidos aguardando atendimento: lembrete a cada 5 minutos enquanto permanecerem sem resposta.
- Atualização do catálogo: lembretes frequentes e periódicos, com o objetivo de incentivar a manutenção constante das informações e disponibilidades dos produtos.

O intervalo exato dos lembretes de atualização do catálogo será definido durante a implementação.

## 2.4. Painel completo de pedidos

O sistema disponibilizará uma área específica para gerenciamento das comandas, organizada por situação:

- Novos pedidos.
- Pedidos confirmados.
- Pedidos em rota.
- Pedidos prontos para retirada.
- Pedidos finalizados.
- Pedidos negados.
- Pedidos cancelados.

O atendente poderá consultar os detalhes e atualizar os status dos pedidos conforme as regras de negócio.

## 2.5. Modo de exibição para preparo

O painel terá uma opção de exibição simplificada, voltada à organização e ao acompanhamento dos pedidos durante o expediente.

Somente pedidos com status **Pedido Confirmado** entrarão na fila.

O modo de exibição não terá um status intermediário de preparação. A organização do preparo será realizada pelo próprio atendimento do estabelecimento.

A partir dessa tela, o atendente poderá:

- Consultar os pedidos confirmados.
- Acompanhar a fila.
- Identificar os produtos e quantidades solicitados.
- Atualizar o status conforme a modalidade de atendimento.

Para pedidos com entrega, o atendente poderá alterar diretamente de **Pedido Confirmado** para **Pedido em Rota**.

Para pedidos com retirada, poderá alterar diretamente de **Pedido Confirmado** para **Pedido Pronto para Retirada**.

## 2.6. Organização da fila de preparação

As comandas serão organizadas em uma fila seguindo a ordem de confirmação dos pedidos, do mais antigo para o mais recente.

A organização seguirá o princípio FIFO (First In, First Out).

O modo de exibição apresentará três cartões por vez.

Cada cartão deverá apresentar:

- Nome do cliente.
- Produtos solicitados.
- Quantidades.
- Observações relevantes.
- Status do pedido.

Uma indicação adicional mostrará a quantidade de pedidos restantes na fila.

Quando um pedido avançar para outra etapa, o próximo ocupará automaticamente o espaço disponível.

A ordem da fila não poderá ser reorganizada manualmente pelo atendente na primeira versão.

## 2.7. Histórico de pedidos

O painel disponibilizará uma área para consulta dos pedidos anteriores.

O atendente poderá visualizar:

- Pedidos entregues.
- Pedidos negados.
- Pedidos cancelados.
- Pedidos recusados automaticamente.

Os detalhes das comandas permanecerão disponíveis para consulta.

## 2.8. Gerenciamento de produtos e estoque

O contratante e os atendentes poderão gerenciar os produtos por meio de uma mesma interface, respeitando as permissões de cada perfil.

Os controles de quantidade permitirão aumentar ou diminuir o estoque.

As alterações ficarão pendentes até que o usuário pressione o botão de atualização.

O sistema deverá registrar as modificações de estoque.

A alteração de preços será exclusiva do contratante e não estará disponível para o atendente.

## 2.9. Disponibilidade dos produtos

Cada produto terá uma opção para habilitar ou desabilitar sua disponibilidade.

- Produtos desabilitados não poderão receber novos pedidos.
- Produtos habilitados poderão ser exibidos normalmente no catálogo, respeitando as demais condições de estoque e comercialização.
- A disponibilidade será independente da quantidade física em estoque.

O atendente poderá ativar ou desativar produtos sem precisar alterar sua quantidade física.

## 2.10. Pesquisa e localização de pedidos

O painel terá uma ferramenta de pesquisa, representada por um ícone de lupa.

O atendente poderá localizar pedidos utilizando:

- Nome do cliente.
- Número de celular do cliente.
- Codido do produto

Após localizar o pedido, poderá consultar seus detalhes e realizar as operações permitidas.

## 2.11. Cancelamento de pedidos

O atendente poderá consultar as solicitações de cancelamento realizadas pelos clientes.

Também poderá localizar diretamente uma comanda por meio da ferramenta de pesquisa.

Ao analisar o pedido, deverá verificar se o cancelamento pode ser aceito.

A regra operacional estabelecida é que o cancelamento somente poderá ser aceito caso o preparo ainda não tenha sido iniciado.

A plataforma não terá um status específico para indicar o início da preparação nesta versão. A avaliação será realizada pelo atendente.

Quando aprovado:

1. O atendente seleciona a opção **Cancelar pedido**.
2. O sistema altera o status para **Pedido Cancelado**.
3. O sistema registra a operação.
4. O estoque reservado é restaurado conforme a composição do pedido.
5. O cliente poderá visualizar a atualização em sua área de acompanhamento.

Quando o cancelamento não for aceito, o pedido continuará seu fluxo normal.

---

# 3. Fluxo do contratante

O contratante é o responsável pelo estabelecimento e possui acesso administrativo completo às funcionalidades da própria loja.

Será possível criar uma conta gratuitamente e cadastrar um estabelecimento na plataforma.

## 3.1. Primeiro acesso e configuração do estabelecimento

1. O contratante realiza seu cadastro na plataforma.
2. Informa seus dados pessoais e cria suas credenciais de acesso.
3. Cadastra o estabelecimento.
4. Informa os dados básicos da loja.
5. Adiciona o nome e a imagem do estabelecimento.
6. Configura as modalidades de atendimento.
7. Configura as taxas de entrega.
8. Configura os horários de funcionamento.
9. Organiza o catálogo.
10. Finaliza a configuração inicial.

O estabelecimento ficará inicialmente com o status **Pendente de publicação**.

O contratante poderá preparar sua loja e organizar as informações, mas ela não ficará disponível publicamente até a autorização do administrador da plataforma.

## 3.2. Gerenciamento do catálogo

O contratante poderá:

- Cadastrar produtos.
- Editar nome, descrição, foto, categoria e preço.
- Definir e atualizar o estoque.
- Configurar venda por quantidade disponível ou por preparação.
- Ativar ou desativar produtos.
- Criar categorias personalizadas.
- Editar categorias existentes.
- Excluir categorias.
- Organizar os produtos dentro das categorias.

### Organização visual do catálogo

O catálogo terá uma seção padrão de produtos recentes.

Além dela, o contratante poderá criar categorias personalizadas, como:

- Salgados.
- Doces.
- Bebidas.
- Combos.
- Sobremesas.

O cliente poderá navegar pelas categorias para encontrar os produtos.

Um produto poderá pertencer a uma categoria.

O contratante poderá alterar a categoria de um produto quando desejar.

A seção de produtos recentes será automática.

A exclusão de uma categoria não deverá excluir os produtos vinculados a ela. Os produtos deverão ser reorganizados ou permanecer temporariamente sem categoria.

## 3.3. Configuração de entrega e retirada

O contratante poderá:

- Ativar ou desativar a modalidade de entrega.
- Ativar ou desativar a retirada no estabelecimento.
- Cadastrar bairros ou regiões atendidas.
- Definir uma taxa de entrega específica para cada região.
- Alterar as taxas cadastradas.
- Excluir regiões.
- Informar o endereço do estabelecimento para retirada.

### Taxas por região

Cada região cadastrada terá uma taxa de referência.

Exemplo:

| Região | Taxa de entrega |
|---|---:|
| Bairro A | R$ 3,00 |
| Bairro B | R$ 5,00 |
| Bairro C | R$ 7,00 |

O sistema utilizará a taxa correspondente quando o cliente selecionar uma região cadastrada.

### Bairro não listado

O catálogo também apresentará a opção **Bairro não listado**.

Quando selecionada:

- O cliente poderá finalizar o pedido normalmente.
- A comanda será gerada sem incluir uma taxa de entrega.
- O cliente será informado de que haverá uma cobrança adicional.
- O estabelecimento combinará o valor diretamente com o cliente.

Essa cobrança será externa à plataforma e não será adicionada ao valor da comanda.

## 3.4. Configuração de funcionamento

O contratante poderá:

- Definir os dias de funcionamento.
- Configurar os horários de abertura e fechamento para cada dia.
- Definir dias em que o estabelecimento não funciona.
- Fechar a loja manualmente.
- Reabrir a loja manualmente.

### Fechamento automático

Ao atingir o horário programado de abertura, a loja ficará disponível automaticamente, desde que não exista um fechamento manual por tempo indeterminado ou uma suspensão administrativa.

Ao atingir o horário de fechamento, passará automaticamente para **Loja fechada**.

### Fechamento manual

O contratante terá duas opções:

**Fechar temporariamente**

- A loja ficará fechada imediatamente.
- Não aceitará novos pedidos.
- Permanecerá visível publicamente.
- Voltará a abrir automaticamente no próximo horário programado de funcionamento.

**Fechar por tempo indeterminado**

- A loja permanecerá fechada mesmo após o próximo horário programado.
- Somente voltará a aceitar pedidos quando o contratante decidir reabri-la manualmente.

## 3.5. Gerenciamento de atendentes

O contratante terá acesso ao gerenciamento dos perfis auxiliares vinculados ao seu estabelecimento.

Poderá:

- Criar contas individuais para atendentes.
- Definir o nome e as credenciais iniciais de acesso.
- Consultar os atendentes cadastrados.
- Desativar e reativar contas.
- Permitir que cada atendente altere sua própria senha.

Cada atendente terá suas próprias credenciais.
### Permissões do atendente

O atendente terá permissões operacionais limitadas, podendo:

- Visualizar e gerenciar pedidos.
- Confirmar e negar pedidos.
- Atualizar estoque.
- Ativar e desativar produtos.
- Atualizar o andamento dos pedidos.

Não poderá:

- Alterar preços.
- Modificar configurações administrativas.
- Gerenciar as contas de outros atendentes.
- Alterar informações administrativas do estabelecimento.

O contratante terá acesso completo às funcionalidades da própria loja.

## 3.6. Painel administrativo e indicadores

O contratante terá acesso a todas as funcionalidades operacionais disponíveis ao atendente, além de uma área administrativa com indicadores do estabelecimento.

### Resumo de pedidos

O painel apresentará:

- Total de pedidos recebidos.
- Pedidos confirmados.
- Pedidos entregues.
- Pedidos negados.
- Pedidos cancelados.

### Indicadores de vendas

O contratante poderá visualizar:

- Valor total registrado em pedidos.
- Quantidade de produtos vendidos.
- Produtos mais vendidos.
- Histórico de vendas.

### Filtros de consulta

Os indicadores poderão ser consultados por:

- Hoje.
- Últimos 7 dias.
- Mês atual.
- Período personalizado.

Os valores apresentados serão calculados com base nos pedidos registrados na plataforma.

Não representarão necessariamente pagamentos recebidos ou valores financeiros efetivamente confirmados.

Pedidos negados e cancelados não serão contabilizados como vendas concluídas.

O contratante também poderá acessar o catálogo, gerenciar pedidos, utilizar o modo de preparação, administrar atendentes e modificar as configurações do estabelecimento.

---

# 4. Fluxo do administrador da plataforma

O administrador da plataforma possui autoridade sobre todos os estabelecimentos cadastrados.

Esse perfil é independente dos perfis de contratante e atendente.

Seu painel será separado dos painéis utilizados pelos estabelecimentos.

## 4.1. Gerenciamento de estabelecimentos

O administrador poderá:

- Visualizar todos os estabelecimentos cadastrados.
- Consultar informações de cada estabelecimento.
- Visualizar estabelecimentos pendentes de publicação.
- Aprovar ou recusar solicitações de publicação.
- Publicar estabelecimentos.
- Retirar estabelecimentos do ar.
- Suspender temporariamente estabelecimentos.
- Reativar estabelecimentos suspensos.
- Consultar o estado atual de cada loja.

## 4.2. Estados dos estabelecimentos

Os estabelecimentos poderão apresentar diferentes situações:

**Pendente de publicação**

A loja foi cadastrada, mas ainda não recebeu autorização para ficar pública.

**Publicada**

A loja foi autorizada e está disponível publicamente, respeitando seu próprio horário e estado de funcionamento.

**Suspensa ou retirada do ar**

A loja foi retirada do ar pelo administrador da plataforma e não poderá ser acessada publicamente.

## 4.3. Controle de disponibilidade

O contratante poderá fechar sua loja temporariamente ou por tempo indeterminado, mas não poderá retirá-la da plataforma.

O administrador poderá retirar qualquer loja do ar a qualquer momento.

Quando isso acontecer:

- A página pública ficará indisponível.
- O estabelecimento não aparecerá normalmente na exploração pública.
- O contratante não poderá reverter a suspensão por conta própria.
- Somente o administrador poderá autorizar a reativação.

A autorização do administrador prevalecerá sobre a disponibilidade configurada pelo contratante.

---

# 5. Fluxo de estoque e preparação

O sistema utilizará dois controles independentes para administrar a disponibilidade dos produtos.

## 5.1. Estoque físico disponível

Representa a quantidade de unidades que o estabelecimento possui disponíveis para venda imediata.

Esse valor não poderá ficar negativo.

## 5.2. Contador de preparação pendente

Representa a quantidade de unidades solicitadas pelos clientes que ultrapassa o estoque físico disponível e precisará ser preparada pelo estabelecimento.

Esse contador será visível somente para o contratante e os atendentes.

Ele não representará estoque físico negativo.

## 5.3. Venda por quantidade disponível

Quando um cliente realizar um pedido dentro da quantidade disponível:

1. O sistema verifica o estoque.
2. Reserva a quantidade solicitada.
3. Atualiza o estoque físico.
4. Registra os itens na comanda.

## 5.4. Venda por preparação

Cada produto poderá ter configurações próprias para permitir:

- Venda por quantidade disponível.
- Pedido para preparação.
- As duas modalidades simultaneamente.

Quando a preparação estiver habilitada, o sistema poderá aceitar uma quantidade superior ao estoque físico disponível.

Exemplo:

Estoque físico: 2 unidades.

Quantidade solicitada: 5 unidades.

Resultado:

- Estoque físico: 0.
- Preparação pendente: 3 unidades.

O sistema não deverá registrar estoque físico negativo.

## 5.5. Reposição e atualização do estoque

O contratante e os atendentes poderão atualizar o estoque manualmente.

Essa necessidade existe porque o estabelecimento também poderá realizar vendas presenciais, vendas pelo WhatsApp e reposições de produtos fora da plataforma.

Quando houver reposição de produtos, o sistema deverá permitir informar:

- Quantidade produzida ou recebida para atender à demanda pendente.
- Quantidade que ficará disponível para novas vendas.

O sistema deverá atualizar os dois controles sem contabilizar uma mesma unidade duas vezes.

## 5.6. Pedidos simultâneos

O sistema deverá impedir que dois clientes consumam simultaneamente a mesma quantidade disponível.

A verificação e atualização do estoque deverão ocorrer de maneira segura, utilizando mecanismos de controle de concorrência no banco de dados.

Caso dois clientes tentem adquirir as últimas unidades:

- O primeiro pedido processado corretamente terá sua quantidade reservada.
- O segundo pedido receberá uma mensagem informando a indisponibilidade.
- Caso a preparação esteja habilitada, o sistema poderá sugerir que a quantidade solicitada seja registrada como demanda de preparação.

## 5.7. Restauração do estoque

Quando um pedido for negado ou cancelado, o sistema deverá restaurar as quantidades reservadas.

A restauração deverá considerar a composição original do pedido:

- Quantidade retirada do estoque físico.
- Quantidade registrada como preparação pendente.

O objetivo é impedir perdas ou duplicações na contabilização do estoque.

---

# 6. Fluxo de cancelamentos e recusas

O sistema diferenciará situações em que o pedido não será concluído.

## 6.1. Pedido negado pelo estabelecimento

Quando o estabelecimento não puder ou não quiser aceitar um pedido:

1. O atendente ou contratante seleciona a opção de negar.
2. O pedido recebe o status **Pedido Negado**.
3. O sistema registra a operação.
4. O estoque reservado é restaurado.
5. O cliente recebe a atualização na área de acompanhamento.

## 6.2. Pedido recusado automaticamente

Quando um pedido permanecer aguardando atendimento por 30 minutos sem que o estabelecimento tome uma decisão:

1. O sistema identifica que o prazo foi ultrapassado.
2. O pedido é recusado automaticamente.
3. O sistema registra a ocorrência como recusa automática.
4. O estoque reservado é restaurado.
5. O cliente recebe a atualização.

A recusa automática deverá ser diferenciada da recusa manual no histórico.

## 6.3. Pedido cancelado

Quando o cliente solicitar o cancelamento:

1. A solicitação será enviada ao estabelecimento ou o cliente poderá entrar em contato pelo WhatsApp.
2. O atendente ou contratante localizará o pedido.
3. Analisará a solicitação.
4. Decidirá se o cancelamento poderá ser realizado.
5. Caso aprovado, registrará o cancelamento no sistema.
6. O pedido receberá o status **Pedido Cancelado**.
7. O estoque reservado será restaurado, conforme a composição original do pedido.

A regra operacional é que o cancelamento somente deverá ser aceito quando o preparo ainda não tiver sido iniciado.

Não haverá controle automático de início da preparação nesta versão. A análise ficará sob responsabilidade do estabelecimento.

## 6.4. Diferenciação dos resultados

O sistema deverá distinguir:

- **Pedido Negado:** recusado manualmente pelo estabelecimento.
- **Pedido recusado automaticamente:** recusado pelo sistema por ausência de resposta dentro do prazo.
- **Pedido Cancelado:** cancelado após solicitação e aprovação do estabelecimento.

Essas situações deverão permanecer diferenciadas no histórico.

---

# 7. Fluxo de notificações

O sistema deverá manter os usuários do estabelecimento informados sobre as atividades importantes.

## 7.1. Notificação de novo pedido

Quando um cliente finalizar uma compra:

1. O sistema registra o pedido.
2. Envia uma notificação ao estabelecimento.
3. Reproduz o alerta sonoro correspondente ao recebimento de novo pedido.
4. O pedido aparece na seção de novos pedidos do painel.

O alerta será identificado como "Som A".

## 7.2. Lembretes de pedidos aguardando atendimento

Enquanto existirem pedidos sem resposta:

- O sistema emitirá lembretes a cada 5 minutos.
- O objetivo será evitar que pedidos permaneçam esquecidos no painel.
- Os lembretes deixarão de ocorrer quando os pedidos pendentes forem tratados.

## 7.3. Lembretes de atualização do catálogo

O sistema também emitirá lembretes frequentes e periódicos para incentivar a atualização do catálogo e do estoque.

O alerta será identificado como "Som B".

O objetivo é reduzir a possibilidade de clientes encontrarem produtos indisponíveis ou informações desatualizadas.

O intervalo exato será definido durante a implementação.

## 7.4. Central de notificações

O painel terá uma central de notificações para armazenar os avisos recebidos.

O usuário poderá consultar notificações anteriores, mesmo que não tenha visualizado o alerta no momento em que foi emitido.

---

# 8. Automatizações dos pedidos

O sistema terá algumas operações automáticas para reduzir a necessidade de acompanhamento manual constante.

## 8.1. Recusa automática após 30 minutos

Pedidos que permanecerem no status **Seu pedido foi enviado ao nosso atendente** por mais de 30 minutos serão recusados automaticamente.

O sistema deverá:

- Atualizar o status.
- Registrar que a recusa foi automática.
- Restaurar o estoque reservado.
- Atualizar o acompanhamento do cliente.

## 8.2. Conclusão automática após três horas em rota

Pedidos que permanecerem no status **Pedido em Rota** por mais de três horas serão automaticamente alterados para **Pedido Entregue**.

Essa regra tem como objetivo evitar que pedidos permaneçam indefinidamente em andamento.

O sistema deverá registrar que a conclusão ocorreu automaticamente.

Essa alteração não representa confirmação de recebimento pelo cliente. É apenas uma conclusão automática baseada no tempo decorrido.

---

# 9. Fluxo de pagamentos

Na primeira versão, a plataforma não realizará processamento financeiro.

O cliente apenas informará a forma de pagamento escolhida.

## 9.1. Formas disponíveis

- Dinheiro.
- Pix.
- Cartão de débito.
- Cartão de crédito.

## 9.2. Pagamento em dinheiro

Quando selecionar dinheiro, o cliente deverá informar:

- Se precisa de troco.
- Para qual valor precisa de troco.

## 9.3. Registro financeiro

A plataforma armazenará a forma de pagamento informada e os valores registrados na comanda.

Não haverá:

- Processamento de Pix.
- Integração com bancos.
- Processamento de cartões.
- Confirmação automática de recebimento.
- Gestão financeira ou contábil.

O estabelecimento será responsável por receber o pagamento diretamente do cliente.

---

# 10. Fluxo de entrega e retirada

O sistema permitirá que cada estabelecimento ofereça uma ou ambas as modalidades de atendimento.

## 10.1. Entrega

Quando o cliente escolher entrega:

1. Informa seu endereço.
2. Seleciona seu bairro ou região.
3. O sistema verifica se existe uma taxa cadastrada.
4. Caso exista, apresenta a taxa correspondente.
5. Caso não exista, apresenta a opção **Bairro não listado**.
6. O cliente confirma o pedido.
7. O estabelecimento recebe a comanda.

Após confirmar o pedido, o atendente poderá alterar diretamente seu status para **Pedido em Rota** quando a entrega sair do estabelecimento.

A plataforma não será responsável pelo gerenciamento de entregadores.

## 10.2. Retirada no estabelecimento

Quando o cliente escolher retirada:

1. Seleciona a modalidade de retirada.
2. Confirma o pedido.
3. O estabelecimento recebe a comanda.
4. Após a confirmação, o pedido entra na fila de preparação.
5. Quando estiver pronto, o atendente altera o status para **Pedido Pronto para Retirada**.
6. Quando o cliente buscar o pedido, o atendente seleciona **Marcar como Entregue**.
7. O pedido passa para **Pedido Entregue**.

## 10.3. Conclusão das modalidades

Para pedidos com entrega:

Pedido Confirmado → Pedido em Rota → Pedido Entregue.

Para pedidos com retirada:

Pedido Confirmado → Pedido Pronto para Retirada → Pedido Entregue.

---

# 11. Indicadores e acompanhamento administrativo

O contratante terá acesso a indicadores gerais sobre o funcionamento do estabelecimento.

## 11.1. Resumo de pedidos

O painel apresentará:

- Total de pedidos recebidos.
- Pedidos confirmados.
- Pedidos entregues.
- Pedidos negados.
- Pedidos cancelados.

## 11.2. Indicadores de vendas

O contratante poderá consultar:

- Valor total registrado em pedidos.
- Quantidade de produtos vendidos.
- Produtos mais vendidos.
- Histórico de vendas.

## 11.3. Filtros de consulta

Os indicadores poderão ser consultados por:

- Hoje.
- Últimos 7 dias.
- Mês atual.
- Período personalizado.

Os valores apresentados serão calculados com base nos pedidos registrados na plataforma.

Não representarão necessariamente pagamentos recebidos ou valores financeiros efetivamente confirmados.

Pedidos negados e cancelados não serão contabilizados como vendas concluídas.

---

# 12. Regras gerais dos fluxos

Para manter o comportamento da plataforma consistente, algumas regras deverão ser respeitadas em todos os fluxos.

1. O cliente poderá navegar pela plataforma sem cadastro, mas precisará estar autenticado para finalizar uma compra.
2. Cada estabelecimento terá seu próprio catálogo, estoque, configurações e pedidos.
3. O contratante terá acesso administrativo completo ao próprio estabelecimento.
4. Os atendentes terão contas individuais e permissões operacionais limitadas.
5. O administrador da plataforma terá autoridade sobre a publicação e disponibilidade pública dos estabelecimentos.
6. O contratante poderá fechar sua loja, mas não poderá retirá-la da plataforma sem solicitar ao administrador geral.
7. Produtos desabilitados não poderão receber novos pedidos.
8. O estoque físico não poderá assumir valores negativos.
9. A demanda de preparação será controlada separadamente do estoque físico.
10. Os pedidos deverão manter um histórico de alterações.
11. As ações importantes deverão identificar o usuário responsável ou o sistema, quando realizadas automaticamente.
12. Os valores financeiros apresentados serão baseados nos registros dos pedidos, sem representar necessariamente pagamentos efetivamente recebidos.
13. As taxas de entrega de bairros não cadastrados serão negociadas diretamente entre estabelecimento e cliente, sem integração com o valor da comanda.
14. Os pedidos deverão seguir os fluxos de status correspondentes à modalidade de atendimento.
15. As operações automáticas deverão ser registradas para permitir consulta posterior.

