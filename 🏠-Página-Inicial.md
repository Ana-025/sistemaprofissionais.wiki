## 🛠️ Sistema Web - Visão Geral

Este repositório contém a documentação do sistema web composto por três principais camadas: **Frontend**, **Backend** e **Banco de Dados**, todos integrados em uma arquitetura moderna baseada em APIs RESTful e banco de dados na nuvem (Azure SQL).


# 📊 Diagrama de Contexto

O sistema é acessado por três tipos de usuários: **Usuário**, **Prestador** e **Administrador**, todos utilizando um navegador web.

## 🧑‍💻 Atores

- **Usuário/Prestador:** Acessam uma interface comum no navegador.
- **Administrador:** Acessa um painel administrativo exclusivo.

## 🧱 Componentes

- **Frontend:** Desenvolvido com React, exibe a interface gráfica e lida com a interação do usuário.
- **Backend:** Criado com Express.js (Node.js), processa as requisições recebidas e realiza operações no banco.
- **Banco de Dados:** Utiliza Azure SQL, com consultas SQL do tipo CRUD (Create, Read, Update, Delete).

## 🔄 Fluxo de Interação

1. O usuário interage com o sistema via navegador.
2. O frontend (React) transforma as ações em requisições HTTP.
3. O backend (Express.js) processa as requisições e acessa o Azure SQL.
4. Os dados são persistidos ou recuperados no banco e retornados ao frontend.


![WhatsApp Image 2025-05-04 at 15 25 21 (1)](https://github.com/user-attachments/assets/3028ccd1-c324-46e0-8f7f-ffead50f3717)


# 🧱 Diagrama de Container

Apresenta uma divisão clara entre as camadas **Frontend** e **Backend**, com comunicação via API REST.

## 🔹 1. Frontend

- Desenvolvido em **React**, com:
  - **Vite:** Empacotamento e otimização.
  - **Material UI (MUI):** Componentes de interface visual.
- Responsável por renderizar a interface e captar interações do usuário.
- Envia requisições REST para o backend via HTTP.

## 🔹 2. Backend (Node.js)

- Desenvolvido em **Node.js** com **Express.js**.
- Expõe uma **API RESTful** que:
  - Processa autenticações (com JWT),
  - Valida dados,
  - Realiza operações de CRUD no banco de dados.

## 🔹 3. Banco de Dados - Azure SQL

- Banco relacional hospedado na nuvem.
- Alta disponibilidade e integração com outros serviços Azure.
- Utilizado para persistência dos dados do sistema.

![WhatsApp Image 2025-05-04 at 15 25 21 (1)](https://github.com/user-attachments/assets/52a21859-8929-456d-b360-231bf060af0f)


# 🧩 Diagrama de Componente

O **Diagrama de Componente** apresenta a arquitetura modular do sistema, destacando os principais componentes de software e como eles se relacionam. Este modelo ajuda a entender a separação de responsabilidades dentro do código e a organização geral da aplicação.

## 🎯 Objetivo

- Mostrar os **módulos principais** que compõem o sistema (frontend, backend, banco de dados).
- Detalhar os **componentes internos** de cada módulo.
- Identificar **interfaces e dependências** entre os componentes.

## Camada de Rotas (*.routes.js) 
Cada arquivo de rota direciona as requisições para os controladores correspondentes: 
servicos.routes.js – Gerencia as rotas relacionadas a serviços. 
usuarios.routes.js – Responsável pelas rotas de usuários. 
login.routes.js – Lida com as rotas de autenticação e login.  

## Camada de Controladores (*.controller.js) 
servico.controller.js – Controla as operações sobre os serviços, incluindo autenticação (auth.middleware.js) e verificação de tipo de usuário (verificarTipo.js). 
usuario.controller.js – Processa as ações relacionadas aos usuários e transmite ao serviço de usuários (usuario.service.js) e ao serviço de serviços (servico.service.js), quando necessário. 
login.controller.js – Gerencia o fluxo de autenticação, como login e verificação de credenciais.  

## Camada de Serviços (*.service.js) 
usuario.service.js – Implementa a lógica de manipulação dos dados dos usuários. 
servico.service.js – Trata das regras e operações relacionadas aos serviços disponibilizados pelo sistema.  

## Middlewares e Utilitários 
auth.middleware.js – Middleware de autenticação que valida tokens ou sessões, garantindo a segurança nas rotas protegidas. 

![WhatsApp Image 2025-05-04 at 15 34 17 (1)](https://github.com/user-attachments/assets/6594bbe6-1c4b-4572-b2d5-8fbfe1a50dae)

# 🌐 Frontend - React

A interface do sistema foi desenvolvida com **React**, utilizando ferramentas modernas para melhorar desempenho e usabilidade.

## Tecnologias Utilizadas

- **React**: Biblioteca principal para construção da UI.
- **Vite**: Empacotador rápido e leve.
- **Material UI (MUI)**: Componentes prontos e personalizáveis para layout e design.
- **Axios ou Fetch API**: Requisições HTTP para o backend.

## Principais Funcionalidades no momento

- Login e autenticação
- Cadastro e solicitação de serviços
- Interface separada para usuários e administradores

# 🔧 Backend - Node.js / Express

A API do sistema foi construída utilizando **Node.js** com o framework **Express.js**, que permite criar rotas e middleware de forma ágil.

## Funcionalidades
Atualmente, o backend da aplicação está funcionando com sucesso as partes de login de usuários, cadastro de serviços e exibição de serviços. Essas operações estão sendo executadas por meio dos métodos HTTP.

## Exemplos de Endpoints
POST: Utilizado para cadastrar novos serviços e realizar login. 
GET: Responsável pela exibição e consulta de serviços disponíveis. 
PUT: Utilizado para a edição de serviços existentes. 
DELETE: Responsável pela exclusão de serviços. 

Regras de Permissão por Tipo de Usuário  
Usuário Administrador: Possui permissão total sobre o sistema, incluindo cadastro, edição, exclusão e visualização de todos os serviços. 
Usuário Prestador: Pode cadastrar novos serviços (POST). Tem permissão para editar (PUT) e excluir (DELETE) apenas os serviços que ele mesmo cadastrou. Pode também visualizar os serviços disponíveis (GET). 

Usuário Comum: Tem acesso restrito à visualização de serviços (GET). Não possui permissão para cadastrar, editar ou excluir serviços
- API RESTful com rotas para autenticação, cadastro e gestão de serviços.
- Autenticação com **JWT (JSON Web Token)**.
- Camada de serviço com regras de negócio.
- Comunicação direta com o banco de dados via drivers ou ORM.

## Exemplos de Endpoints

# 🗄️ Banco de Dados - Azure SQL

O sistema utiliza um banco de dados relacional hospedado na nuvem via **Azure SQL Server**.

## Características

- Escalável e de alta disponibilidade.
- Suporte total a SQL.
- Integração nativa com serviços do Azure.

## Operações Realizadas

- Criação de usuários e serviços.
- Consulta e atualização de registros.
- Relacionamentos normalizados.

## Segurança

- Conexão segura entre backend e Azure SQL.
- Acesso controlado com autenticação e permissões definidas.

















