## 🛠️ Sistema Web - Visão Geral

Este sistema contém a documentação do sistema web composto por três principais camadas: Frontend, Backend e Banco de Dados, todos integrados em uma arquitetura moderna baseada em APIs RESTful e banco de dados na nuvem (Azure SQL). O sistema tem como objetivo conectar usuários que procuram serviços a prestadores que desejam divulgá-los. A plataforma oferece funcionalidades de busca, cadastro, moderação e gerenciamento de serviços, com controle de acesso por perfil (usuário, prestador e administrador). A API do sistema foi construída utilizando Node.js com o framework Express.js, que permite criar rotas e middleware de forma ágil.

# 📊 Diagrama de Contexto
O sistema interage com três tipos principais de usuários:

**Usuário Visitante:**

Pesquisar serviços com filtros
Visualizar serviços disponíveis
Cadastrar-se como prestador
Login no Sistema

**Prestador de Serviços:**
Acessar com login
Cadastrar, editar e excluir seus próprios serviços

**Administrador:**
Moderar e aprovar/reprovar serviços
Gerenciar perfis de prestadores

## 🧑‍💻 Atores
**Usuário Visitante –** Alguém que acessa o sistema sem cadastro inicial.

**Prestador de Serviços –** Usuário que se cadastra para oferecer serviços.

**Administrador do Sistema –** Responsável pela gestão e moderação dos serviços.

## 🧱 Componentes

- **Frontend:** Desenvolvido com React, exibe a interface gráfica e lida com a interação do usuário.
- **Backend:** Criado com Express.js (Node.js), processa as requisições recebidas e realiza operações no banco.
- **Banco de Dados:** Utiliza Azure SQL, com consultas SQL do tipo CRUD (Create, Read, Update, Delete).

## 🔄 Fluxo de Interação

1. O usuário interage com o sistema via navegador.
2. O frontend (React) transforma as ações em requisições HTTP.
3. O backend (Express.js) processa as requisições e acessa o Azure SQL.
4. Os dados são persistidos ou recuperados no banco e retornados ao frontend.

**1. Usuário Visitante**
Pesquisar Serviços: Permite busca por filtros como nome, categoria, localização etc.
Visualizar Serviços: Permite consultar todos os serviços disponíveis publicamente.
Cadastrar como Prestador: Acesso a um formulário para criar um perfil de prestador e começar a oferecer serviços.

**2. Prestador de Serviços**
Login no Sistema: Autenticação de prestador já cadastrado.
Gerenciar Serviços: Criar, editar ou excluir seus próprios serviços.

**3. Administrador do Sistema**
Aprovar ou Rejeitar Serviços: Ações de moderação, avaliando se os serviços atendem aos critérios da plataforma.
Gerenciar Prestadores: Visualização e controle dos perfis de prestadores (ex: banir, suspender, editar permissões).


![WhatsApp Image 2025-07-05 at 12 06 42](https://github.com/user-attachments/assets/5b1fe8af-d47e-412d-9fc9-88268294ab55)


# 🧱 Diagrama de Container

Apresenta uma divisão clara entre as camadas Frontend e Backend, com comunicação via API REST.

O nosso sistema é dividido em contêineres que representam os principais blocos técnicos da arquitetura:

## 🔹 1. Frontend (React ou Bootstrap)

- Desenvolvido em React, com:
  - Vite: Empacotamento e otimização.
  - Material UI (MUI): Componentes de interface visual.
- Responsável por renderizar a interface e captar interações do usuário.
- Envia requisições REST para o backend via HTTP.
- Interface Web consumida via navegador por todos os usuários.

## 🔹 2. Backend API (Node.js ou Django)
- Contém a lógica de negócios e expõe os endpoints REST.
- Desenvolvido em Node.js com Express.js.

## 🔹 3. Serviço de Autenticação (JWT ou OAuth2)
- Responsável por login, logout e controle de sessões seguras.

## 🔹 4. Banco de Dados - (PostgreSQL ou MySQL)
- Armazena todas as informações estruturadas dos usuários e serviços.
- Banco relacional hospedado na nuvem.
- Alta disponibilidade e integração com outros serviços Azure.
- Utilizado para persistência dos dados do sistema.

## 🔹 5. Armazenamento de Imagens (Azure Blob Storage ou similar)
- Responsável por upload e recuperação de imagens dos serviços.

![WhatsApp Image 2025-07-05 at 12 06 05](https://github.com/user-attachments/assets/ac5d83a4-b216-4e05-9786-b8677e8a5d11)


# 🧩 Diagrama de Componente

O **Diagrama de Componente** apresenta a arquitetura modular do sistema, destacando os principais componentes de software e como eles se relacionam. 

## 🎯 Objetivo

- Mostrar os **módulos principais** que compõem o sistema (frontend, backend, banco de dados).
- Detalhar os **componentes internos** de cada módulo.
- Identificar **interfaces e dependências** entre os componentes.

## Camada de Rotas (*.routes.js) 
Cada arquivo de rota direciona as requisições para os controladores correspondentes: 
- **servicos.routes.js:** Gerencia as rotas relacionadas a serviços. 
- **usuarios.routes.js:** Responsável pelas rotas de usuários. 
- **login.routes.js:** Lida com as rotas de autenticação e login.  

## Camada de Controladores (*.controller.js) 
-**servico.controller.js:** Controla as operações sobre os serviços, incluindo autenticação (auth.middleware.js) e verificação de tipo de usuário (verificarTipo.js). 
-**usuario.controller.js:** Processa as ações relacionadas aos usuários e transmite ao serviço de usuários (usuario.service.js) e ao serviço de serviços (servico.service.js), quando necessário. 
-**login.controller.js:** Gerencia o fluxo de autenticação, como login e verificação de credenciais.  

## Camada de Serviços (*.service.js) 
-**usuario.service.js:** Implementa a lógica de manipulação dos dados dos usuários. 
-**servico.service.js:** Trata das regras e operações relacionadas aos serviços disponibilizados pelo sistema.  

## Middlewares e Utilitários 
auth.middleware.js – Middleware de autenticação que valida tokens ou sessões, garantindo a segurança nas rotas protegidas. 

## O sistema está subdividido nos seguintes componentes:

**Frontend:**A interface gráfica do sistema foi desenvolvida com (React ou Bootstrap), que consome a API REST, utilizando ferramentas modernas para melhorar desempenho e usabilidade.
**API de Serviços:**Responsável pela lógica de negócio, validações e exposição dos endpoints da aplicação.
**Módulo de Autenticação:**Gerencia login, geração de tokens e segurança das sessões.
**Módulo Administrativo:**Interface e lógica para moderação de serviços por parte dos administradores.
**Banco de Dados:**Armazena serviços, usuários, sessões e outras entidades.
**Armazenamento de Imagens:**Upload e acesso de arquivos de imagem dos serviços cadastrados.

![WhatsApp Image 2025-07-05 at 12 07 08](https://github.com/user-attachments/assets/9d07d7a2-51ca-485c-842e-6402f7ef5a17)


# ⚙️ Tecnologias Utilizadas

**Camada e Tecnologia Sugerida**
Frontend: ReactJS, Bootstrap
Backend: Node.js ou Django
Autenticação: JWT ou OAuth2
Banco de Dados: PostgreSQL ou MySQL
Armazenamento de Imagens: Azure Blob Storage ou equivalente

- **React**: Biblioteca principal para construção da UI.
- **Vite**: Empacotador rápido e leve.
- **Material UI (MUI)**: Componentes prontos e personalizáveis para layout e design.
- **Axios ou Fetch API**: Requisições HTTP para o backend.

# 🚀 Funcionalidades Principais do Sistema

# 🔍 1. Buscar e Visualizar Serviços
Permitir que qualquer usuário (mesmo sem login) pesquise e visualize serviços oferecidos.
Filtros por categoria, localização, nome etc.
Exibição das informações públicas do serviço (descrição, imagem, contato).

# 📝 2. Cadastro de Prestador de Serviços
Formulário para que um usuário visitante possa se registrar como prestador.
Criação de perfil com dados pessoais, contato e área de atuação.

# 🔐 3. Login e Autenticação
Login de usuários (prestadores ou administradores).
Uso de autenticação segura com JWT ou OAuth2.
Validação de credenciais e controle de sessões.

# 🧰 4. Gerenciamento de Serviços (Prestador)
Criar, editar e excluir os próprios serviços.
Upload de imagens do serviço (como portfólio ou ilustração).
Atualização de status, descrição e dados de contato.

# ✅ 5. Moderação de Serviços (Administrador)
Visualizar serviços pendentes de aprovação.
Aprovar ou rejeitar com base em critérios da plataforma.
Garantir que o conteúdo seja legítimo, ético e funcional.

# 👤 6. Gerenciamento de Prestadores (Administrador)
Visualizar a lista de prestadores cadastrados.
Alterar permissões, bloquear ou excluir contas em caso de irregularidades.

# 🖼️ 7. Upload e Armazenamento de Imagens
Upload de imagens associadas aos serviços (feita pelo prestador).
Armazenamento externo (ex: Azure Blob Storage ou similar).
Recuperação e exibição nas páginas de visualização pública.

## Exemplos de Endpoints
- **POST:** Utilizado para cadastrar novos serviços e realizar login. 
- **GET:** Responsável pela exibição e consulta de serviços disponíveis. 
- **PUT:** Utilizado para a edição de serviços existentes. 
- **DELETE:** Responsável pela exclusão de serviços. 

**Regras de Permissão por Tipo de Usuário**  
- **Usuário Administrador:** Possui permissão total sobre o sistema, incluindo cadastro, edição, exclusão e visualização de todos os serviços. 
- **Usuário Prestador:** Pode cadastrar novos serviços (POST). Tem permissão para editar (PUT) e excluir (DELETE) apenas os serviços que ele mesmo cadastrou. Pode também visualizar os serviços disponíveis (GET). 
- **Usuário Comum:** Tem acesso restrito à visualização de serviços (GET). Não possui permissão para cadastrar, editar ou excluir serviços.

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

# 📌 Glossário
Usuário Visitante: Qualquer pessoa acessando sem login.

Prestador: Usuário que oferece serviços.

Administrador: Responsável pela moderação e controle do sistema.

Serviço: Cadastro de um trabalho/atividade oferecida pelo prestador.



















