# Diário de desenvolvimento
1. Objetivo

Este documento tem como objetivo registrar a evolução do desenvolvimento da plataforma, desde sua concepção até sua implementação e disponibilização.

O diário servirá como histórico das atividades realizadas, decisões técnicas, dificuldades encontradas e conhecimentos adquiridos durante o projeto.

Além de acompanhar o progresso, permitirá compreender como as soluções foram construídas e quais mudanças ocorreram ao longo do desenvolvimento.
2. Organização dos registros

Cada registro deverá apresentar:
Informação	Descrição
Data	Dia em que a atividade foi realizada.
Etapa	Fase ou módulo relacionado à atividade.
Atividade	O que foi realizado.
Decisões	Escolhas feitas durante o desenvolvimento.
Dificuldades	Problemas encontrados.
Soluções	Como os problemas foram resolvidos.
Aprendizados	Conhecimentos adquiridos.
Próximos passos	Atividades previstas para continuidade.

Os registros deverão ser objetivos, mas suficientemente detalhados para permitir a compreensão do processo posteriormente.
3. Histórico de desenvolvimento
Registro 01 — Concepção e planejamento

Etapa: Planejamento inicial.

Atividades realizadas:

    Identificação de uma dificuldade enfrentada por pequenos comerciantes e consumidores em cidades do interior.

    Análise das limitações de grandes plataformas de delivery para pequenos estabelecimentos.

    Identificação do WhatsApp como principal canal de atendimento e realização de pedidos nesse cenário.

    Idealização de uma plataforma com cardápio digital e controle de estoque.

    Definição dos principais objetivos da solução.

Decisões:

    Desenvolver uma plataforma voltada inicialmente para pequenos estabelecimentos.

    Priorizar a simplicidade de utilização e a acessibilidade.

    Não depender de integrações complexas com grandes plataformas de delivery.

    Oferecer funcionalidades que auxiliem tanto os consumidores quanto os comerciantes.

Registro 02 — Documentação e levantamento de requisitos

Etapa: Modelagem do produto.

Atividades realizadas:

    Elaboração da visão geral.

    Levantamento dos requisitos funcionais e não funcionais.

    Definição das regras de negócio.

    Mapeamento dos fluxos de utilização.

    Modelagem inicial do banco de dados.

Documentos produzidos:

    01-visao-geral.md

    02-requisitos.md

    03-regras-de-negocio.md

    04-fluxos-do-sistema.md

    05-modelagem-do-banco.md

Decisões:

Estruturar o funcionamento da plataforma antes de iniciar a implementação, reduzindo ambiguidades e facilitando o planejamento técnico.
Registro 03 — Definição da arquitetura

Etapa: Planejamento técnico.

Atividades realizadas:

    Escolha das tecnologias.

    Definição da arquitetura monolítica modular.

    Planejamento da organização interna do backend.

    Definição da estrutura do frontend.

    Escolha do banco de dados.

    Planejamento da autenticação e segurança.

    Definição das estratégias de armazenamento e comunicação.

    Planejamento da implantação.

Tecnologias definidas:

    Python.

    Django.

    HTML, CSS e JavaScript.

    PostgreSQL.

    Git e GitHub.

Decisões:

    Utilizar Django como framework principal.

    Desenvolver o frontend integrado aos templates do Django.

    Utilizar PostgreSQL como banco de dados.

    Organizar a aplicação em módulos independentes.

    Utilizar o ORM do Django para operações comuns com o banco.

    Começar com armazenamento local de imagens.

    Utilizar comunicação HTTP tradicional e Fetch API conforme a necessidade.

    Começar com hospedagem gerenciada (PaaS).

Documento produzido:

    06-arquitetura.md
