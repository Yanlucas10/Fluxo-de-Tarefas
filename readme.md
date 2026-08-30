Fluxo de Tarefas

📌 Sobre o projeto

O Fluxo de Tarefas é uma aplicação web desenvolvida com a plataforma
Bubble, utilizando uma abordagem No-Code/Low-Code.

O sistema foi criado para facilitar o gerenciamento de atividades entre
gestores e funcionários, permitindo que o gestor cadastre tarefas,
defina prioridades e prazos e atribua cada atividade a um funcionário.

O funcionário, por sua vez, acessa suas tarefas, consulta as informações
de cada atividade e pode marcar uma tarefa como concluída.

🎯 Objetivo

O objetivo do projeto é criar uma solução simples para organizar e
acompanhar tarefas de uma equipe, substituindo controles manuais por um
sistema centralizado.

A aplicação permite:

Cadastrar e autenticar usuários;

Diferenciar usuários por perfil;

Separar gestor e funcionário;

Criar tarefas;

Definir responsável pela tarefa;

Definir prioridade;

Definir prazo;

Exibir as tarefas do funcionário;

Concluir tarefas;

Retirar tarefas concluídas da lista de tarefas pendentes.

👥 Público-alvo

O sistema é destinado principalmente a:

Gestores, responsáveis por criar e distribuir tarefas;

Funcionários, responsáveis por executar e concluir as atividades
atribuídas.

⚙️ Funcionalidades

🔐 Login

O sistema possui autenticação de usuários.

Após o login, o sistema identifica o usuário atual e permite que ele
acesse as funcionalidades correspondentes ao seu perfil.

👨‍💼 Perfil de usuário

Cada usuário possui um campo de perfil que diferencia:

gestor

funcionario

Essa separação é utilizada para controlar a lógica da aplicação.

📝 Criação de tarefas

O gestor pode criar uma nova tarefa informando:

Título;

Descrição;

Responsável;

Prioridade;

Prazo.

A tarefa também registra o gestor responsável pela criação.

👤 Atribuição

No campo Responsável, são apresentados somente usuários com perfil
de funcionário.

Dessa forma, o gestor não aparece como opção para receber uma tarefa.

📋 Minhas Tarefas

O funcionário possui uma área chamada Minhas Tarefas.

Nessa área são exibidas as tarefas atribuídas ao usuário atualmente
conectado.

Quando existem várias tarefas, cada uma aparece individualmente com suas
respectivas informações e botão Concluir.

✅ Conclusão de tarefas

Ao clicar em Concluir, o sistema altera o status da tarefa
correspondente para:

Concluído

As tarefas concluídas deixam de aparecer na lista de tarefas pendentes.

🗄️ Banco de dados

O projeto utiliza o banco de dados integrado ao Bubble.

User

A entidade User possui, entre outros, os seguintes campos:

Campo      Tipo   Descrição

name     text   Nome do usuário
email    text   E-mail utilizado no acesso
perfil   text   Define se o usuário é gestor ou funcionário

Task

A entidade Task possui os seguintes campos principais:

Campo             Tipo     Descrição

title           text     Título da tarefa
description     text     Descrição da atividade
assignee        User     Funcionário responsável
gestor          User     Gestor relacionado à tarefa
priority        text     Prioridade da tarefa
status_option   Status   Situação da tarefa
due_date        date     Prazo para conclusão

Relacionamento

A tarefa possui referências para usuários através dos campos:

assignee → funcionário responsável pela execução;

gestor → gestor relacionado à tarefa.

Isso permite separar quem criou/gerencia a tarefa de quem deve
executá-la.

🔄 Workflows

Os principais workflows implementados são:

Criar tarefa

O gestor abre a opção Nova Tarefa;

Preenche as informações;

Seleciona um funcionário como responsável;

O sistema cria um novo registro Task;

A tarefa recebe o status inicial definido no sistema.

Exibir tarefas

A área Minhas Tarefas utiliza um Repeating Group para listar as
tarefas.

O filtro considera:

assignee = Current User

status_option = Em andamento

Assim, o funcionário visualiza somente suas próprias tarefas que ainda
estão pendentes.

Concluir tarefa

O funcionário clica em Concluir;

O workflow identifica a tarefa da célula atual;

O status da tarefa é alterado para Concluído;

Como a lista mostra somente tarefas Em andamento, a tarefa
concluída desaparece da lista.

Abrir e fechar Minhas Tarefas

O botão Minhas Tarefas controla a exibição do grupo que contém a
lista de tarefas, permitindo abrir e fechar a área de tarefas.

🛠️ Tecnologias utilizadas

Bubble

Banco de dados nativo do Bubble

Workflows do Bubble

Repeating Groups

Sistema de autenticação do Bubble

Interface Web responsiva

🚀 Desenvolvimento e testes

O projeto foi desenvolvido e testado utilizando o ambiente de
desenvolvimento do Bubble.

Durante os testes foram verificados:

Login;

Identificação do usuário;

Separação entre gestor e funcionário;

Criação de tarefas;

Seleção do responsável;

Exibição de múltiplas tarefas;

Conclusão de tarefas;

Atualização da lista após a conclusão.

Após a validação, a aplicação pode ser publicada no ambiente de produção
do Bubble.

📊 Possíveis melhorias futuras

O projeto pode receber novas funcionalidades em versões futuras, como:

🔔 Notificações de novas tarefas;

⏰ Alertas de prazo próximo;

📊 Dashboard com indicadores;

📅 Calendário de tarefas;

🔎 Pesquisa e filtros;

📈 Relatórios de tarefas concluídas;

💬 Comentários nas tarefas;

🗂️ Histórico de tarefas concluídas;

🔐 Regras de privacidade mais avançadas.

🎓 Contexto acadêmico

Este projeto foi desenvolvido como atividade acadêmica relacionada ao
desenvolvimento de um produto digital utilizando uma plataforma
No-Code/Low-Code.

A proposta demonstra a aplicação prática de:

Modelagem de dados;

Desenvolvimento de interface;

Autenticação;

Regras de negócio;

Workflows;

Relacionamento entre dados;

Testes e validação de uma aplicação web.

👨‍💻 Autor

Yan Lucas

Projeto desenvolvido para fins acadêmicos.