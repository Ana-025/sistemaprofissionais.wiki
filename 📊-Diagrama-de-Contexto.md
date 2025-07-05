O sistema interage com três tipos principais de usuários:

**Usuário Visitante:**
Pesquisar serviços com filtros
Visualizar serviços disponíveis
Cadastrar-se como prestador
Login no Sistema.

**Prestador de Serviços:**
Acessar com login
Cadastrar, editar e excluir seus próprios serviços.

**Administrador:**
Moderar e aprovar/reprovar serviços
Gerenciar perfis de prestadores.

## 🧑‍💻 Atores
**Usuário Visitante –** Alguém que acessa o sistema sem cadastro inicial.

**Prestador de Serviços –** Usuário que se cadastra para oferecer serviços.

**Administrador do Sistema –** Responsável pela gestão e moderação dos serviços.

## 🧱 Componentes

- **Frontend:** Desenvolvido com React, exibe a interface gráfica e lida com a interação do usuário.
- **Backend:** Criado com Express.js (Node.js), processa as requisições recebidas e realiza operações no banco.
- **Banco de Dados:** Utilizamos Azure SQL, com consultas SQL do tipo CRUD (Create, Read, Update, Delete).

## 🔄 Fluxo de Interação

1. O usuário interage com o sistema via navegador.
2. O frontend (React) transforma as ações em requisições HTTP.
3. O backend (Express.js) processa as requisições e acessa o Azure SQL.
4. Os dados são persistidos ou recuperados no banco e retornados ao frontend.

**1. Usuário Visitante**
-**Pesquisar Serviços:** Permite busca por filtros como nome, categoria, localização etc.
-**Visualizar Serviços:** Permite consultar todos os serviços disponíveis publicamente.
-**Cadastrar como Prestador:** Acesso a um formulário para criar um perfil de prestador e começar a oferecer serviços.

**2. Prestador de Serviços**
-**Login no Sistema:** Autenticação de prestador já cadastrado.
-**Gerenciar Serviços:** Criar, editar ou excluir seus próprios serviços.

**3. Administrador do Sistema**
-**Aprovar ou Rejeitar Serviços:** Ações de moderação, avaliando se os serviços atendem aos critérios da plataforma.
-**Gerenciar Prestadores:** Visualização e controle dos perfis dos prestadores (ex: banir, suspender, editar permissões).


![WhatsApp Image 2025-07-05 at 12 06 42](https://github.com/user-attachments/assets/5b1fe8af-d47e-412d-9fc9-88268294ab55)

