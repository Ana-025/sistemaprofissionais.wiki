O **Diagrama de Componente** apresenta a arquitetura modular do sistema, destacando os principais componentes de software e como eles se relacionam. 

## 🎯 Objetivo

- Nós queremos mostrar os **módulos principais** que compõem o sistema (frontend, backend, banco de dados).
- Nós queremos detalhar os **componentes internos** de cada módulo.
- Nós queremos identificar **interfaces e dependências** entre os componentes.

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

**Frontend:**
A interface gráfica do sistema foi desenvolvida com (React ou Bootstrap), que consome a API REST, utilizando ferramentas modernas para melhorar desempenho e usabilidade.
**API de Serviços:**
Responsável pela lógica de negócio, validações e exposição dos endpoints da aplicação.
**Módulo de Autenticação:**
Gerencia login, geração de tokens e segurança das sessões.
**Módulo Administrativo:**
Interface e lógica para moderação de serviços por parte dos administradores.
**Banco de Dados:**
Armazena serviços, usuários, sessões e outras entidades.
**Armazenamento de Imagens:**
Upload e acesso de arquivos de imagem dos serviços cadastrados.


![WhatsApp Image 2025-07-05 at 12 07 08](https://github.com/user-attachments/assets/9d07d7a2-51ca-485c-842e-6402f7ef5a17)

