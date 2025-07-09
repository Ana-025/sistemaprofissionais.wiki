Apresenta uma divisão clara entre as camadas Backend, com comunicação via API REST.

O nosso sistema é dividido em contêineres que representam os principais blocos técnicos da arquitetura:

## 🔹 1. Backend API (Node.js)
- Contém a lógica de negócios e expõe os endpoints REST.
- Desenvolvido em Node.js com Express.js.

## 🔹 2. Serviço de Autenticação (JWT ou OAuth2)
- Responsável por login, logout e controle de sessões seguras.

## 🔹 3. Banco de Dados - (Azure SQL)
- Armazena todas as informações estruturadas dos usuários e serviços.
- Banco relacional hospedado na nuvem.
- Alta disponibilidade e integração com outros serviços Azure.
- Utilizado para persistência dos dados do sistema.

## 🔹 4. Armazenamento de Imagens (Azure Blob Storage)
- Responsável por upload e recuperação de imagens dos serviços.

![image](https://github.com/user-attachments/assets/8418c8c0-d843-4b04-ae1c-cb2606e960ef)


