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

