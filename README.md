<div align="center">

# Portal de Saúde — JWT + PWA

**Aplicação didática de saúde com autenticação JWT, perfis de acesso e frontend PWA.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

</div>

## Sobre

Aplicação fullstack didática com **Node.js, Express, MongoDB, Mongoose, JWT e frontend em HTML/CSS/JavaScript**. O cadastro público diferencia **pacientes** (CPF) e **médicos** (CRM e especialidade); ambos usam o mesmo fluxo de login. A gestão da lista de contas é exclusiva do perfil `admin`.

O backend serve o frontend e a documentação Swagger, e o frontend funciona como PWA instalável.

## Funcionalidades

- Cadastro público de pacientes e médicos.
- Login com JWT e sessão persistida no cliente.
- Perfil `admin` com CRUD completo de usuários.
- Área do paciente e área do médico com dados próprios.
- Documentação interativa da API com Swagger UI.
- PWA com manifest e Service Worker.
- Testes automatizados com `node:test`.
- Deploy preparado para Render com `render.yaml`.

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Node.js 20.13+, Express 4, Mongoose 8, JWT, bcryptjs |
| Banco | MongoDB local ou MongoDB Atlas |
| Frontend | HTML5, CSS3, JavaScript, PWA |
| Documentação | Swagger UI Express |
| Testes | `node --test` |

## Estrutura

```text
.
├── frontend/
│   ├── index.html
│   ├── usuarios.html
│   ├── auth.js
│   ├── usuarios.js
│   ├── style.css
│   ├── manifest.json
│   └── service-worker.js
├── scripts/
│   └── promote-admin.js
├── src/
│   ├── config/swagger.js
│   ├── controllers/
│   │   ├── authController.js
│   │   └── userController.js
│   ├── middlewares/
│   │   ├── adminMiddleware.js
│   │   ├── authMiddleware.js
│   │   └── asyncHandler.js
│   ├── models/User.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── userRoutes.js
│   └── server.js
├── test/authController.test.js
├── render.yaml
└── README.md
```

## Como executar

### Pré-requisitos

- Node.js 20.13+
- MongoDB local ou MongoDB Atlas

### Instalação

```bash
git clone https://github.com/JGOliveiraQ/crud_jwa.git
cd crud_jwa
npm install
cp .env.example .env
```

Configure o `.env`:

```env
MONGO_URI=mongodb://127.0.0.1:27017/portal-saude
JWT_SECRET=uma-chave-aleatoria-longa
PORT=3000
```

> `JWT_SECRET` deve ser uma chave aleatória longa. Nunca envie o `.env` ao GitHub.

### Executar

```bash
npm run dev
```

- Aplicação: `http://localhost:3000`
- Swagger: `http://localhost:3000/api-docs`
- Testes: `npm test`

## Perfis e permissões

| Perfil | Acesso |
|---|---|
| `paciente` | Próprios dados e área do paciente |
| `medico` | Próprios dados, CRM e especialidade |
| `admin` | Listagem, criação, edição e remoção de usuários |

O cadastro público aceita apenas `medico` ou `paciente`; não é possível criar administradores pela API.

### Promover um administrador

Cadastre uma conta normalmente e execute:

```bash
npm run promote-admin -- email@exemplo.com
```

O comando altera apenas uma conta existente e exige o MongoDB configurado.

## Endpoints principais

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/auth/register` | Cadastro de paciente ou médico |
| `POST` | `/api/auth/login` | Login e emissão do JWT |
| `GET` | `/api/users/me` | Dados da conta autenticada |
| `GET` | `/api/users` | Lista usuários (admin) |
| `GET` | `/api/users/:id` | Busca usuário (admin) |
| `POST` | `/api/users` | Cria usuário (admin) |
| `PUT` | `/api/users/:id` | Atualiza usuário (admin) |
| `DELETE` | `/api/users/:id` | Remove usuário (admin) |

### Exemplo de cadastro

```json
{
  "nome": "Maria Silva",
  "email": "maria@exemplo.com",
  "senha": "senha-forte",
  "role": "paciente",
  "cpf": "000.000.000-00"
}
```

Para médico, substitua `cpf` por `crm` e `especialidade`.

## Deploy no Render

O repositório inclui `render.yaml`. Para publicar:

1. Crie um banco no MongoDB Atlas e libere o acesso de rede do Render.
2. Crie um Blueprint no Render apontando para este repositório.
3. Informe `MONGO_URI` com a connection string do Atlas.
4. O Render gera `JWT_SECRET` automaticamente.

## Segurança e LGPD

Este é um projeto **didático**. Não use dados reais de saúde. Antes de qualquer uso em produção, implemente:

- Controles adequados à LGPD.
- Recuperação de conta e política de sessão.
- Validação robusta de CPF/CRM.
- Revisão de segurança e auditoria.

## Licença

Projeto acadêmico desenvolvido para fins de estudo.
