# Modelagem do Banco de Dados

## 1. Objetivo

Este documento apresenta a modelagem conceitual do banco de dados da plataforma.

O objetivo é identificar as entidades necessárias, suas responsabilidades, os relacionamentos entre elas e as principais regras de integridade.

A modelagem será utilizada como referência durante o desenvolvimento da aplicação.

Nesta etapa, não estamos definindo comandos SQL nem a implementação física do banco. Primeiro, precisamos compreender como as informações serão organizadas e relacionadas.

---

## 2. Organização geral

O banco de dados será organizado em grupos de entidades:

| Grupo             | Entidades                                       |
|-------------------|-------------------------------------------------|
| Usuários e acesso | Usuario, VinculoEstabelecimento                 |
| Estabelecimentos  | Estabelecimento, HorarioFuncionamento           |
| Catálogo          | Categoria, Produto                              |
| Pedidos           | Pedido, ItemPedido, HistoricoPedido             |
| Estoque           | EstoqueProduto, MovimentacaoEstoque             |
| Entrega           | RegiaoEntrega, TaxaEntrega, ConfiguracaoEntrega | 
| Comunicação       | Notificacao                                     |

Essa divisão representa uma organização conceitual. Durante a implementação, algumas informações poderão ser agrupadas ou divididas conforme as necessidades técnicas.

---

# 3. Usuários e vínculos

## 3.1. Usuario

Representa todas as pessoas cadastradas na plataforma, independentemente de possuírem vínculos administrativos com estabelecimentos.

Toda conta poderá utilizar as funcionalidades comuns da plataforma, como explorar estabelecimentos, consultar produtos, realizar pedidos e acompanhar suas compras.

As funções administrativas serão determinadas pelos vínculos do usuário com cada estabelecimento. Assim, uma mesma pessoa poderá ser contratante de uma loja, atendente de outra e utilizar normalmente as funcionalidades de cliente em ambas ou em qualquer outro estabelecimento.

Não haverá um vínculo ou papel exclusivo de cliente. As funcionalidades de compra serão nativas de todas as contas, sem necessidade de alternância entre modos.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| nome | Nome da pessoa. |
| telefone | Número obrigatório e único, utilizado para login. |
| email | Endereço opcional e único, também utilizado para login. |
| senha_hash | Senha armazenada por meio de hash seguro. |
| data_criacao | Data e hora do cadastro. |
| status_conta | Indica se a conta está ativa ou inativa. |
| administrador_plataforma | Identifica contas com acesso administrativo global. |

### Regras

1. Toda conta deverá possuir um número de celular.
2. O telefone será único na plataforma.
3. O e-mail será opcional, mas, quando informado, deverá ser único.
4. O usuário poderá entrar utilizando telefone ou e-mail e senha.
5. Senhas nunca serão armazenadas em texto puro.
6. Contas inativas não poderão acessar a plataforma.
7. Contas de administrador global não poderão ser excluídas.
8. Todas as contas terão acesso às funcionalidades comuns de cliente, independentemente dos vínculos administrativos.
9. As permissões administrativas serão determinadas pelos vínculos ativos com os estabelecimentos ou pela autorização de administrador global.
10. O usuário não precisará alternar entre um modo de cliente e um modo administrativo para utilizar as diferentes funcionalidades.

## 3.2. VinculoEstabelecimento

Representa a relação entre um usuário e um estabelecimento.

Essa entidade determina a função do usuário dentro de cada loja.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único do vínculo. |
| usuario_id | Usuário relacionado. |
| estabelecimento_id | Estabelecimento relacionado. |
| funcao | Contratante ou atendente. |
| contratante_principal | Identifica o contratante principal, quando aplicável. |
| status_vinculo | Indica se o vínculo está ativo ou inativo. |
| data_criacao | Data de criação do vínculo. |
| data_encerramento | Data de encerramento, quando aplicável. |

### Regras

1. Um usuário poderá possuir vínculos com vários estabelecimentos.
2. Um estabelecimento poderá possuir vários usuários vinculados.
3. Um usuário poderá ser contratante de uma loja e atendente de outra.
4. Contratantes terão acesso administrativo completo ao estabelecimento.
5. Atendentes terão acesso operacional, sem permissões administrativas.
6. Um estabelecimento poderá ter mais de um contratante.
7. O contratante principal poderá transferir a administração.
8. O administrador global também poderá realizar transferências.
9. Um contratante não poderá desativar sua conta enquanto possuir vínculos de contratante sem antes transferi-los.
10. A desativação de uma conta encerra seu acesso, mas preserva os registros históricos.
11. A saída de um atendente de uma loja encerra seu vínculo, sem excluir sua conta pessoal.
12. Transferências e encerramentos de vínculos deverão ser registrados.

A estrutura deverá permitir que uma mesma pessoa tenha diferentes funções em estabelecimentos diferentes.

---

# 4. Estabelecimentos

## 4.1. Estabelecimento

Representa cada loja cadastrada na plataforma.

A conta do estabelecimento será independente das contas pessoais dos contratantes. O acesso ao painel será realizado por usuários autorizados.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| nome | Nome comercial. |
| descricao | Apresentação do estabelecimento. |
| telefone_comercial | Telefone de contato da loja. |
| endereco | Endereço físico. |
| data_criacao | Data de cadastro. |
| status_publicacao | Situação da autorização para aparecer na plataforma. |
| status_funcionamento | Situação operacional da loja. |

### Regras

1. Uma pessoa poderá cadastrar mais de um estabelecimento.
2. Um estabelecimento poderá possuir vários contratantes.
3. O telefone comercial será independente do telefone pessoal dos contratantes.
4. Cada estabelecimento terá seu próprio catálogo, estoque, horários e configurações.
5. O estabelecimento poderá permanecer publicado mesmo quando estiver fechado.
6. Uma loja suspensa pelo administrador global ficará indisponível publicamente.

### Situação de publicação

A publicação será controlada pelo administrador global.

Estados previstos:

- Pendente de publicação.
- Publicada.
- Suspensa ou retirada do ar.

### Situação de funcionamento

O funcionamento será controlado pelo estabelecimento e por suas regras de horário.

Estados previstos:

- Aberta.
- Fechada temporariamente.
- Fechada por tempo indeterminado.

A suspensão administrativa terá prioridade sobre as configurações de funcionamento da loja.

## 4.2. HorarioFuncionamento

Armazena os horários de funcionamento de cada estabelecimento.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| estabelecimento_id | Estabelecimento relacionado. |
| dia_semana | Dia da semana. |
| horario_abertura | Horário de início. |
| horario_fechamento | Horário de encerramento. |
| ativo | Indica se o período está habilitado. |

### Regras

1. Cada estabelecimento poderá configurar horários individualmente.
2. Será permitido cadastrar mais de um período no mesmo dia.
3. Será permitido funcionamento após a meia-noite.
4. O sistema deverá abrir e fechar automaticamente conforme os horários cadastrados.
5. Um fechamento manual por tempo indeterminado impedirá a abertura automática.
6. A reabertura após fechamento indeterminado dependerá de ação do contratante.

---

# 5. Catálogo

## 5.1. Categoria

Representa os agrupamentos utilizados para organizar os produtos.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| estabelecimento_id | Loja proprietária. |
| nome | Nome da categoria. |
| descricao | Descrição opcional. |

### Regras

1. Uma categoria pertence a apenas um estabelecimento.
2. Um estabelecimento poderá possuir várias categorias.
3. Produtos poderão ficar sem categoria.
4. A exclusão de uma categoria não excluirá seus produtos.
5. Produtos associados à categoria excluída ficarão sem categoria até uma nova associação.

## 5.2. Produto

Representa cada item comercializado por um estabelecimento.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| estabelecimento_id | Loja proprietária. |
| categoria_id | Categoria relacionada, podendo ser vazio. |
| nome | Nome do produto. |
| descricao | Descrição apresentada ao cliente. |
| imagem | Referência à imagem principal. |
| preco | Preço unitário. |
| ativo | Indica se o produto está habilitado para venda. |
| permite_estoque | Indica se permite venda limitada ao estoque disponível. |
| permite_preparacao | Indica se permite pedidos acima do estoque disponível. |
| data_criacao | Data de cadastro. |
| data_atualizacao | Última atualização. |

### Regras

1. Cada produto pertence a um único estabelecimento.
2. Um produto poderá pertencer a uma categoria ou ficar sem categoria.
3. Inicialmente, cada produto terá uma imagem principal.
4. As imagens serão armazenadas fora do banco de dados, mantendo-se apenas sua referência.
5. Um produto poderá ser cadastrado como produto independente, mesmo quando representar uma variação de outro item.
6. Produtos desativados não poderão receber novos pedidos.
7. Produtos com estoque zerado poderão continuar ativos quando a preparação estiver habilitada.
8. Contratantes poderão alterar preços e informações comerciais.
9. Atendentes poderão atualizar estoque e disponibilidade, mas não alterar preços.
10. A exclusão de um produto não poderá comprometer pedidos anteriores.
11. Produtos que já participaram de pedidos deverão ter seus registros históricos preservados.
12. Alterações de preço afetarão somente pedidos futuros.

### Modalidades de venda

Cada produto poderá utilizar uma ou ambas as modalidades:

- Venda limitada ao estoque disponível.
- Venda com possibilidade de preparação sob demanda.

A configuração será independente para cada produto.

---

# 6. Pedidos

## 6.1. Pedido

Representa uma compra realizada por um cliente em determinado estabelecimento.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador interno. |
| codigo_pedido | Código público de identificação. |
| estabelecimento_id | Loja que recebeu o pedido. |
| usuario_id | Cliente responsável. |
| data_criacao | Data e hora do pedido. |
| modalidade | Entrega ou retirada. |
| status | Situação atual. |
| nome_cliente | Nome registrado no momento da compra. |
| telefone_cliente | Telefone registrado no momento da compra. |
| endereco_entrega | Endereço informado para entrega. |
| regiao_entrega_id | Região selecionada, quando cadastrada. |
| taxa_entrega | Valor da taxa aplicada. |
| forma_pagamento | Forma de pagamento escolhida. |
| troco_para | Valor informado para cálculo do troco. |
| observacoes | Informações adicionais. |
| subtotal | Soma dos produtos. |
| valor_total | Valor registrado no pedido. |

### Regras

1. O cliente precisará estar autenticado para finalizar uma compra.
2. Um pedido pertence a um cliente e a um estabelecimento.
3. Um pedido poderá conter vários itens.
4. O pedido deverá preservar os dados do cliente utilizados no momento da compra.
5. O pedido deverá preservar os valores dos produtos no momento da compra.
6. O endereço será obrigatório quando a modalidade for entrega.
7. O endereço de retirada será o endereço cadastrado no estabelecimento.
8. A plataforma não processará pagamentos na primeira versão.
9. A forma de pagamento será registrada apenas como intenção de pagamento.
10. Pedidos com bairro não cadastrado poderão ser finalizados, mas terão aviso sobre a taxa adicional não incluída no valor apresentado.

### Estados previstos

- Aguardando atendimento.
- Confirmado.
- Em rota.
- Pronto para retirada.
- Entregue.
- Negado.
- Cancelado.
- Recusado automaticamente.

O texto público inicial será: "Seu pedido foi enviado ao nosso atendente".

Pedidos aguardando atendimento por 30 minutos serão recusados automaticamente.

Pedidos em rota por mais de três horas serão encerrados automaticamente como entregues, com registro dessa automatização no histórico.

## 6.2. ItemPedido

Representa cada produto incluído em um pedido.

### Campos previstos

| Campo | Descrição | 
|---|---|
| id | Identificador único. |
| pedido_id | Pedido relacionado. |
| produto_id | Produto de origem. |
| nome_produto | Nome registrado no momento da compra. |
| quantidade | Quantidade solicitada. |
| preco_unitario | Preço unitário na compra. |
| subtotal | Valor total do item. |
| quantidade_reservada | Quantidade retirada do estoque disponível e reservada. |
| quantidade_preparacao | Quantidade encaminhada à preparação. |

### Regras

1. Um pedido poderá conter vários itens.
2. Cada item deverá preservar o nome e o preço do produto no momento da compra.
3. As quantidades reservadas e encaminhadas à preparação deverão ser registradas.
4. A composição original do item deverá ser preservada para permitir cancelamentos e devoluções corretas de estoque.
5. Alterações posteriores no produto não modificarão os dados históricos do item.

## 6.3. HistoricoPedido

Registra as alterações de situação e outras operações importantes relacionadas ao pedido.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| pedido_id | Pedido relacionado. |
| status_anterior | Situação anterior. |
| status_novo | Nova situação. |
| usuario_responsavel_id | Usuário responsável, quando aplicável. |
| data_hora | Momento da operação. |
| observacao | Detalhes adicionais. |
| origem | Indica se a operação foi manual ou automática. |

### Regras

1. Alterações importantes deverão gerar registros históricos.
2. Operações manuais deverão identificar o responsável.
3. Operações automáticas deverão identificar o sistema como origem.
4. O histórico não deverá ser apagado durante operações normais.
5. Cancelamentos, recusas e encerramentos automáticos deverão ser registrados.

---

# 7. Estoque e preparação

## 7.1. EstoqueProduto

Representa a situação atual do estoque de cada produto.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| produto_id | Produto relacionado. |
| quantidade_disponivel | Unidades prontas para venda. |
| quantidade_reservada | Unidades comprometidas com pedidos. |
| quantidade_preparacao | Unidades que ainda precisam ser produzidas. |
| data_atualizacao | Última atualização. |

### Regras

1. Cada produto terá um único registro de controle de estoque.
2. O estoque disponível nunca poderá ser negativo.
3. A quantidade reservada representará unidades comprometidas com pedidos.
4. A quantidade de preparação representará a demanda ainda não produzida.
5. As quantidades deverão ser reconciliáveis com os itens dos pedidos e suas movimentações.

## 7.2. MovimentacaoEstoque

Registra as alterações realizadas no estoque.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| produto_id | Produto movimentado. |
| tipo_movimentacao | Tipo de operação. |
| quantidade | Quantidade movimentada. |
| quantidade_anterior | Valor anterior. |
| quantidade_posterior | Valor posterior. |
| usuario_responsavel_id | Responsável pela operação, quando manual. |
| pedido_id | Pedido relacionado, quando aplicável. |
| data_hora | Momento da operação. |
| observacao | Motivo ou explicação. |

### Tipos de movimentação previstos

- Entrada de estoque.
- Saída de estoque.
- Reserva.
- Liberação de reserva.
- Encaminhamento para preparação.
- Atendimento de demanda pendente.
- Ajuste manual.

### Regras

1. Contratantes e atendentes poderão atualizar o estoque.
2. Toda alteração deverá registrar responsável, data e quantidade movimentada.
3. Movimentações históricas não deverão ser simplesmente apagadas ou editadas.
4. Correções deverão ser realizadas por novas movimentações.
5. Reservas e liberações deverão estar relacionadas aos pedidos correspondentes.

### Regras de reserva

O estoque será reservado no momento do envio do pedido.

Se o pedido for negado, recusado automaticamente ou cancelado, as unidades reservadas serão liberadas.

Quando houver preparação sob demanda, a quantidade excedente será registrada separadamente.

### Reposição

Ao registrar uma produção ou reposição, o estabelecimento deverá informar quanto será destinado à demanda pendente e quanto ficará disponível para novas vendas.

O sistema deverá impedir a contabilização duplicada das unidades produzidas.

### Concorrência

As operações de reserva deverão utilizar transações e mecanismos de controle de concorrência no banco de dados.

Isso impedirá que pedidos simultâneos reservem as mesmas unidades.

---

# 8. Entrega e retirada

## 8.1. RegiaoEntrega

Representa uma região atendida pelo estabelecimento.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| estabelecimento_id | Loja relacionada. |
| nome | Nome do bairro ou região. |
| ativo | Indica se a região está disponível para novos pedidos. |

### Regras

1. Cada região pertence a um estabelecimento.
2. Um estabelecimento poderá cadastrar várias regiões.
3. Regiões poderão ser desativadas sem comprometer pedidos anteriores.
4. Pedidos antigos deverão preservar a região utilizada no momento da compra.

## 8.2. TaxaEntrega

Representa o valor cobrado para entregar em determinada região.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| regiao_entrega_id | Região relacionada. |
| valor | Valor da taxa. |
| data_atualizacao | Última atualização. |

### Regras

1. Uma região poderá possuir uma taxa de entrega.
2. Será permitido utilizar taxa zero.
3. Alterações de taxa afetarão somente novos pedidos.
4. Pedidos antigos preservarão o valor originalmente aplicado.

### Bairro não listado

O cliente poderá selecionar a opção "Bairro não listado".

Nesse caso:

- O pedido poderá ser finalizado.
- A taxa adicional não será calculada pela plataforma.
- O valor deverá ser combinado diretamente com o estabelecimento.
- O pedido apresentará o aviso:

"Atenção: este pedido possui uma taxa de entrega adicional não incluída no valor apresentado. Consulte o estabelecimento para saber o valor final da entrega."

## 8.3. ConfiguracaoEntrega

Representa as modalidades de atendimento oferecidas pelo estabelecimento.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| estabelecimento_id | Loja relacionada. |
| permite_entrega | Indica se oferece entrega. |
| permite_retirada | Indica se oferece retirada. |

### Regras

1. O estabelecimento poderá oferecer somente entrega, somente retirada ou ambas.
2. Cada modalidade poderá ser desativada temporariamente.
3. Quando o estabelecimento estiver fechado, não aceitará novos pedidos em nenhuma modalidade.

---

# 9. Notificações

## 9.1. Notificacao

Representa as notificações apresentadas aos usuários nos painéis da plataforma.

### Campos previstos

| Campo | Descrição |
|---|---|
| id | Identificador único. |
| estabelecimento_id | Loja relacionada, quando aplicável. |
| usuario_id | Destinatário, quando aplicável. |
| tipo | Categoria da notificação. |
| titulo | Título apresentado. |
| mensagem | Conteúdo da notificação. |
| data_criacao | Momento da criação. |
| data_leitura | Momento da leitura. |
| pedido_id | Pedido relacionado, quando aplicável. |

### Tipos previstos

- Novo pedido.
- Pedido aguardando atendimento.
- Atualização de catálogo e estoque.
- Alterações importantes.
- Avisos administrativos.

### Regras

1. Notificações deverão respeitar os vínculos e as permissões dos usuários.
2. O histórico de notificações deverá ser preservado.
3. Será permitido marcar notificações como lidas.
4. Notificações poderão estar relacionadas a pedidos ou estabelecimentos.
5. O sistema deverá apresentar notificações conforme o acesso de cada usuário.

### Alerta de novos pedidos

Inicialmente, será utilizada uma notificação contínua enquanto existirem pedidos aguardando confirmação.

O alerta permanecerá ativo enquanto houver pelo menos um pedido pendente.

Quando todos os pedidos forem tratados, o alerta será interrompido.

A frequência e o comportamento sonoro serão avaliados por meio de testes durante o desenvolvimento.

---

# 10. Permissões e auditoria

As permissões serão verificadas no servidor, independentemente dos elementos apresentados na interface.

As funcionalidades da plataforma serão organizadas em dois grupos: funcionalidades comuns a todas as contas e funcionalidades administrativas, liberadas conforme os vínculos e as autorizações de cada usuário.

### Funcionalidades comuns a todas as contas

Todas as contas poderão:

- Explorar estabelecimentos.
- Consultar produtos.
- Realizar pedidos.
- Acompanhar pedidos próprios.
- Consultar o histórico de compras.
- Solicitar cancelamento de pedidos.

Essas funcionalidades não representam um papel ou vínculo específico. Elas estarão disponíveis naturalmente para qualquer usuário autenticado.

### Atendente

Possui acesso operacional aos estabelecimentos aos quais estiver vinculado.

Permissões:

- Visualizar pedidos.
- Confirmar ou negar pedidos.
- Atualizar estoque.
- Ativar ou desativar produtos.
- Atualizar status dos pedidos.
- Utilizar o modo de preparação.
- Consultar pedidos anteriores.

Restrições:

- Não poderá alterar preços.
- Não poderá modificar configurações administrativas do estabelecimento.
- Não poderá gerenciar contas de outros usuários.
- Não poderá transferir a administração do estabelecimento.

### Contratante

Possui as permissões operacionais do atendente e também:

- Gerenciar informações do estabelecimento.
- Cadastrar e editar produtos.
- Alterar preços.
- Gerenciar categorias.
- Configurar horários.
- Gerenciar regiões e taxas.
- Gerenciar atendentes e contratantes.
- Consultar indicadores.
- Transferir a administração conforme as regras estabelecidas.

### Administrador global

Possui acesso administrativo independente dos estabelecimentos.

Responsabilidades:

- Consultar estabelecimentos cadastrados.
- Aprovar ou recusar publicações.
- Publicar ou suspender estabelecimentos.
- Reativar estabelecimentos suspensos.
- Administrar transferências de administração.
- Consultar informações administrativas da plataforma.

### Organização dos acessos

A interface deverá manter as funcionalidades comuns de cliente disponíveis independentemente dos vínculos administrativos.

O acesso aos painéis dos estabelecimentos será realizado por uma área específica, na qual o usuário poderá visualizar as lojas às quais possui vínculo e sua respectiva função.

Por exemplo, uma conta vinculada a dois estabelecimentos poderá visualizar:

- Loja A — Contratante.
- Loja B — Atendente.

Ao selecionar um estabelecimento, o sistema apresentará o painel correspondente às permissões daquele vínculo.

O acesso à área administrativa não deverá impedir o usuário de continuar utilizando as funcionalidades comuns da plataforma.

### Auditoria

Operações importantes deverão registrar:

- Usuário responsável.
- Estabelecimento relacionado.
- Tipo de operação.
- Data e horário.
- Dados relevantes da alteração.

Isso permitirá rastrear alterações de preço, estoque, pedidos, permissões e configurações.

---

# 11. Relacionamentos principais

| Origem | Relacionamento | Destino |
|---|---|---|
| Usuario | Um para muitos | VinculoEstabelecimento |
| Estabelecimento | Um para muitos | VinculoEstabelecimento |
| Estabelecimento | Um para muitos | HorarioFuncionamento |
| Estabelecimento | Um para muitos | Categoria |
| Estabelecimento | Um para muitos | Produto |
| Categoria | Um para muitos | Produto |
| Produto | Um para um | EstoqueProduto |
| Produto | Um para muitos | MovimentacaoEstoque |
| Usuario | Um para muitos | Pedido |
| Estabelecimento | Um para muitos | Pedido |
| Pedido | Um para muitos | ItemPedido |
| Produto | Um para muitos | ItemPedido |
| Pedido | Um para muitos | HistoricoPedido |
| Estabelecimento | Um para muitos | RegiaoEntrega |
| RegiaoEntrega | Um para muitos | TaxaEntrega |
| Estabelecimento | Um para um | ConfiguracaoEntrega |
| Estabelecimento | Um para muitos | Notificacao |

Os relacionamentos representam a estrutura lógica pretendida. Algumas cardinalidades e restrições serão refinadas durante a modelagem lógica.

---

# 12. Considerações técnicas para implementação

Alguns cuidados deverão ser considerados durante a construção do banco:

1. Identificadores internos deverão ser únicos.
2. Chaves estrangeiras deverão garantir a integridade dos relacionamentos.
3. Telefones e e-mails deverão respeitar as regras de unicidade.
4. Valores monetários deverão utilizar tipos numéricos apropriados para evitar erros de precisão.
5. Senhas deverão ser armazenadas por mecanismos seguros de hash.
6. Pedidos deverão preservar informações comerciais e de contato utilizadas no momento da compra.
7. Operações de estoque deverão ser transacionais.
8. Registros históricos importantes não deverão ser apagados junto com dados cadastrais.
9. A autorização de acesso deverá ser verificada no servidor.
10. Operações importantes deverão possuir registros de auditoria.

---

# 13. Pontos reservados para detalhamento futuro

A modelagem conceitual estabelece a estrutura principal, mas alguns aspectos precisarão de aprofundamento antes ou durante a implementação:

- Estrutura definitiva de permissões.
- Detalhamento das operações de estoque e preparação.
- Tratamento de falhas e concorrência em pedidos simultâneos.
- Política de retenção de dados e histórico.
- Estrutura definitiva de notificações.
- Detalhamento dos dados de endereço.
- Possíveis expansões do catálogo, como variações de produtos.
- Escolha do mecanismo de armazenamento de imagens.

Esses pontos não impedem a continuidade do projeto, mas deverão ser resolvidos antes de suas respectivas implementações.

---

## 14. Conclusão

A modelagem apresentada estabelece a estrutura conceitual inicial do banco de dados da plataforma.

Ela contempla usuários, estabelecimentos, permissões, catálogo, pedidos, estoque, preparação, entrega e notificações.

A próxima etapa será a definição da arquitetura da aplicação, incluindo organização do código, tecnologias, comunicação entre as partes do sistema e estrutura do projeto.

A implementação do banco de dados será realizada posteriormente, com base na modelagem lógica e nas decisões arquiteturais.
