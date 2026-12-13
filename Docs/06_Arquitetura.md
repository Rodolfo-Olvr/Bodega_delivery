# Arquitetura do sistema

## 1. Objetivo

Este documento define a arquitetura técnica inicial da plataforma, apresentando as tecnologias escolhidas, a organização interna da aplicação, a comunicação entre seus componentes e as diretrizes para implantação.

A arquitetura deverá permitir o desenvolvimento gradual do sistema, mantendo uma estrutura organizada, segura e preparada para futuras expansões.

A prioridade é utilizar tecnologias acessíveis ao desenvolvimento individual, sem comprometer a possibilidade de evolução da aplicação.

---

## 2. Conjunto tecnológico

A aplicação utilizará as seguintes tecnologias:

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Linguagem principal | Python | Desenvolvimento da lógica da aplicação. |
| Backend | Django | Processamento das requisições e regras de negócio. |
| Frontend | HTML | Estrutura das páginas. |
| Estilização | CSS | Aparência e responsividade. |
| Interatividade | JavaScript | Interações e atualizações dinâmicas. |
| Banco de dados | PostgreSQL | Armazenamento das informações. |
| Controle de versão | Git e GitHub | Histórico e gerenciamento do código-fonte. |

---

## 3. Arquitetura da aplicação

Será adotada uma arquitetura **monolítica modular**.

A aplicação funcionará como um único projeto Django, dividido em módulos independentes, cada um responsável por um conjunto específico de funcionalidades.

Essa abordagem permite manter o desenvolvimento centralizado sem misturar responsabilidades.

### 3.1. Organização dos módulos

Os módulos iniciais previstos são:

| Módulo | Responsabilidade |
|---|---|
| usuarios | Cadastro, autenticação e permissões dos usuários. |
| estabelecimentos | Cadastro, administração e configurações das lojas. |
| produtos | Produtos, categorias, preços e disponibilidade. |
| pedidos | Criação, acompanhamento e gerenciamento de pedidos. |
| estoque | Controle de quantidades, reservas e movimentações. |
| entregas | Regiões, taxas e modalidades de entrega e retirada. |
| notificacoes | Avisos e notificações da plataforma. |

A separação definitiva das responsabilidades poderá ser ajustada durante a implementação, caso seja necessário.

### 3.2. Comunicação entre módulos

Os módulos poderão interagir quando uma operação depender de funcionalidades de outra área.

Por exemplo, a criação de um pedido poderá envolver:

- O módulo de pedidos, responsável pelo registro da compra.
- O módulo de produtos, responsável pelas informações dos itens.
- O módulo de estoque, responsável pelas reservas.
- O módulo de notificações, responsável pelos avisos.

Cada módulo deverá manter suas responsabilidades, evitando concentrar toda a lógica em uma única parte da aplicação.

### 3.3. Justificativa

A arquitetura monolítica modular foi escolhida por oferecer:

- Menor complexidade inicial.
- Facilidade de desenvolvimento e manutenção.
- Organização das funcionalidades.
- Menor necessidade de infraestrutura.
- Possibilidade de expansão futura.

A utilização de microsserviços não faz parte dos objetivos da primeira versão.

---

## 4. Organização interna do backend

O backend será desenvolvido utilizando Django.

Dentro dos módulos, a aplicação seguirá uma separação de responsabilidades baseada nos seguintes componentes:

### 4.1. Models

Representam os dados da aplicação e seus relacionamentos com o banco de dados.

Serão utilizados para definir as entidades, campos, relacionamentos e restrições.

### 4.2. Views

Recebem as requisições dos usuários, coordenam o processamento necessário e determinam a resposta enviada pelo servidor.

### 4.3. Templates

Geram as páginas HTML apresentadas aos usuários, utilizando os recursos de templates do Django.

### 4.4. Services

Concentram operações e regras de negócio que exigem processamento mais elaborado.

Por exemplo, a criação de um pedido poderá utilizar um serviço responsável por validar os itens, calcular os valores e coordenar a reserva de estoque.

Essa separação evita concentrar regras complexas diretamente nas Views ou nos Models.

---

## 5. Organização do frontend

O frontend será integrado ao Django, utilizando templates reutilizáveis.

As tecnologias terão as seguintes responsabilidades:

| Tecnologia | Responsabilidade |
|---|---|
| HTML | Estrutura e conteúdo das páginas. |
| CSS | Aparência, posicionamento e responsividade. |
| JavaScript | Interações e comportamentos dinâmicos. |

### 5.1. Áreas da interface

A interface será organizada em três grandes áreas:

**Área pública**
- Exploração de estabelecimentos.
- Consulta de produtos.
- Catálogos.
- Páginas públicas das lojas.

**Área do usuário**
- Dados da conta.
- Carrinho de compras.
- Histórico de compras.
- Acompanhamento de pedidos.

**Área administrativa**
- Painéis dos estabelecimentos.
- Gerenciamento de produtos e pedidos.
- Controle de estoque.
- Administração global da plataforma.

### 5.2. Reutilização de templates

As páginas deverão compartilhar estruturas comuns sempre que possível.

Por exemplo, cabeçalhos, menus, rodapés e outros elementos poderão ser definidos em templates-base e reutilizados nas demais páginas.

Isso reduz a repetição de código e facilita futuras alterações na interface.

---

## 6. Banco de dados e persistência

O banco de dados utilizado será o PostgreSQL.

A comunicação entre Django e PostgreSQL será realizada prioritariamente pelo ORM do Django (Object-Relational Mapping).

O ORM permite executar operações no banco utilizando Python, sem precisar escrever SQL manualmente para cada consulta.

### 6.1. Diretrizes de utilização

- Utilizar o ORM nas operações comuns.
- Utilizar migrations para controlar alterações na estrutura do banco.
- Aplicar transações em operações que precisam acontecer de maneira conjunta.
- Utilizar restrições de integridade para proteger os dados.
- Recorrer diretamente a SQL apenas quando houver necessidade técnica específica.

### 6.2. Concorrência e integridade

Operações simultâneas deverão ser tratadas com cuidado.

Um exemplo importante é a reserva de estoque: duas compras simultâneas não poderão consumir indevidamente a mesma unidade disponível.

Para isso, serão utilizados mecanismos de transação e controle de concorrência do banco de dados.

---

## 7. Autenticação e segurança

A autenticação será construída utilizando os recursos do Django, com personalização do modelo de usuário desde o início.

### 7.1. Autenticação

O sistema deverá oferecer:

- Login por telefone ou e-mail e senha.
- Telefone obrigatório e único.
- E-mail opcional e único quando informado.
- Senhas armazenadas em hash seguro.
- Gerenciamento de sessões.
- Encerramento de sessão por logout.
- Recuperação de senha inicialmente por e-mail.

### 7.2. Controle de permissões

As permissões serão verificadas no backend.

O sistema deverá respeitar as funções e autorizações definidas na modelagem:

- Funcionalidades comuns de compra disponíveis para todas as contas.
- Atendentes com acesso limitado aos estabelecimentos aos quais estão vinculados.
- Contratantes com permissões administrativas nos estabelecimentos correspondentes.
- Administradores globais com acesso à administração da plataforma.

A interface não será considerada mecanismo de segurança. Ocultar um botão não será suficiente para impedir uma operação: o servidor deverá verificar se o usuário possui autorização.

### 7.3. Proteções

Serão adotadas medidas como:

- Proteção contra CSRF.
- Validação dos dados recebidos.
- Utilização do ORM para reduzir riscos de SQL Injection.
- Proteção de credenciais e configurações sensíveis.
- Utilização de HTTPS em produção.
- Armazenamento seguro de senhas e sessões.

### 7.4. Auditoria

Operações importantes deverão registrar o usuário responsável, o estabelecimento relacionado, o tipo de operação, a data e o horário, além dos dados relevantes da alteração.

O objetivo é permitir rastreabilidade das operações administrativas e operacionais.

---

## 8. Armazenamento de arquivos e imagens

A aplicação distinguirá dois tipos de arquivos: Media e Static.

### 8.1. Media

Representa arquivos enviados pelos usuários, principalmente imagens dos produtos.

Durante o desenvolvimento, esses arquivos serão armazenados localmente.

O banco de dados guardará apenas a referência ou o caminho do arquivo, e não seu conteúdo diretamente.

### 8.2. Static

Representa os arquivos próprios da aplicação, como:

- CSS.
- JavaScript.
- Ícones.
- Imagens utilizadas na interface.

Esses arquivos serão organizados em uma estrutura própria.

### 8.3. Segurança dos arquivos

O envio de imagens deverá contar com:

- Limitação do tamanho dos arquivos.
- Restrição aos formatos permitidos.
- Validação do conteúdo enviado.
- Nomes únicos para evitar conflitos.
- Proteção contra execução de arquivos enviados.

### 8.4. Evolução do armazenamento

Na implantação, as imagens poderão ser migradas para um serviço externo de armazenamento.

A estrutura deverá permitir essa mudança sem exigir alterações significativas na modelagem dos produtos.

---

## 9. Comunicação entre frontend e backend

A aplicação utilizará uma abordagem híbrida de comunicação.

As requisições HTTP tradicionais serão utilizadas como padrão, enquanto a Fetch API será aplicada nas funcionalidades que se beneficiem de atualizações dinâmicas.

### 9.1. Requisições tradicionais

O navegador envia uma requisição ao Django, que processa a operação e devolve uma página HTML.

Essa abordagem será utilizada principalmente na navegação e nos formulários convencionais.

### 9.2. Fetch API

O JavaScript poderá enviar requisições ao Django sem exigir o recarregamento completo da página.

Será utilizada em funcionalidades como:

- Adicionar produtos ao carrinho.
- Atualizar quantidades.
- Atualizar informações do painel.
- Consultar atualizações de pedidos.

### 9.3. Atualizações periódicas

Na primeira versão, informações que precisam de atualização frequente, como novos pedidos no painel administrativo, poderão utilizar consultas periódicas ao servidor.

Soluções mais avançadas de comunicação em tempo real poderão ser avaliadas futuramente.

---

## 10. Estrutura de pastas

A estrutura inicial do projeto será organizada da seguinte maneira:

```text
plataforma/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── apps/
│   ├── usuarios/
│   ├── estabelecimentos/
│   ├── produtos/
│   ├── pedidos/
│   ├── estoque/
│   ├── entregas/
│   └── notificacoes/
│
├── templates/
│   ├── base.html
│   ├── publico/
│   ├── usuario/
│   └── administrativo/
│
├── static/
│   ├── css/
│   ├── js/
│   └── img/
│
├── media/
│
├── docs/
│
├── manage.py
├── requirements.txt
├── .env
└── .gitignore
```

Essa estrutura representa a organização planejada, podendo receber adaptações durante o desenvolvimento.

### 10.1. Arquivos importantes

**requirements.txt**

Registrará as bibliotecas Python utilizadas, permitindo reproduzir o ambiente de desenvolvimento e instalação.


**.gitignore**

Definirá quais arquivos e pastas deverão ser ignorados pelo Git, incluindo ambientes virtuais, arquivos temporários e configurações locais.

---

## 11. Implantação e hospedagem

A aplicação será inicialmente publicada em uma plataforma de hospedagem gerenciada (PaaS).

Essa escolha reduz a complexidade de administração da infraestrutura e permite concentrar os esforços no desenvolvimento e na validação do produto.

A plataforma de hospedagem específica será escolhida posteriormente.

### 11.1. Ambientes

Serão mantidos dois ambientes principais:

**Desenvolvimento**

Utilizado localmente para programar, testar funcionalidades e corrigir problemas.

**Produção**

Ambiente público, no qual a plataforma estará disponível para os estabelecimentos e clientes.

A separação evita que alterações realizadas durante o desenvolvimento prejudiquem o funcionamento da aplicação em produção.

### 11.2. Requisitos de produção

A implantação deverá considerar:

- HTTPS para comunicação segura.
- PostgreSQL como banco de dados de produção.
- Backups periódicos.
- Armazenamento persistente de imagens.
- Variáveis de ambiente para configurações sensíveis.
- Logs para acompanhamento de erros e atividades.
- Domínio próprio para acesso público.

### 11.3. Possibilidade de expansão

A arquitetura deverá permitir uma migração futura para VPS ou infraestrutura em nuvem, caso o crescimento da aplicação justifique maior controle sobre os servidores.

Não será necessário assumir essa complexidade na primeira versão.

---

## 12. Considerações finais

A arquitetura definida busca equilibrar simplicidade, organização e capacidade de expansão.

A utilização do Django, PostgreSQL e frontend integrado permite desenvolver uma aplicação completa sem depender de múltiplos serviços independentes.

A divisão modular das funcionalidades facilitará a manutenção e permitirá desenvolver cada parte gradualmente.

As decisões técnicas específicas que ainda dependem da implementação, como versões das bibliotecas, provedor de hospedagem e serviço externo de armazenamento, serão definidas conforme a evolução do projeto.

Este documento estabelece a arquitetura inicial e servirá como referência para as próximas etapas de desenvolvimento.

