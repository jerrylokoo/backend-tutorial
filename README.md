# 🚀 Tutorial: Criando um Backend com Node.js, Express e Prisma

## 1. Introdução
Neste projeto vamos aprender a criar um backend simples para **cadastrar usuários em um banco de dados**, utilizando boas práticas modernas:
- Express (servidor HTTP)
- Prisma (ORM para banco de dados)
- Zod (validação de dados)
- Bcrypt (hash de senha)
- Middleware de erros (tratamento padronizado)

---

## 2. Estrutura de Pastas

```bash
backend/
  prisma/
    schema.prisma
  src/
    index.js
    routes/
      index.js
      users.js
    middlewares/
      errorHandler.js
  package.json
```

👉 Motivo: separar responsabilidades para manter o código organizado e fácil de entender.

---

## 3. Arquivo `src/index.js`

```js
// Importa o Express (framework para criar servidor HTTP)
import express from "express";

// Importa o CORS (permite que o frontend em outra origem acesse o backend)
import cors from "cors";

// Importa todas as rotas que criamos (em src/routes/index.js)
import routes from "./routes/index.js";

// Importa o middleware de tratamento de erros
import { errorHandler } from "./middlewares/errorHandler.js";

// Cria a aplicação Express
const app = express();

// Middleware que libera o acesso de outros domínios (ex: frontend http://localhost:5173)
app.use(cors());

// Middleware que diz ao Express para entender requisições JSON
// Exemplo: POST { "name": "Diego" } → req.body.name = "Diego"
app.use(express.json());

// Conecta as rotas externas (users, etc) à aplicação
app.use(routes);

// Middleware global de erros (sempre por último)
app.use(errorHandler);

// Define a porta do servidor (usa variável PORT se existir no .env, senão usa 4000)
const PORT = process.env.PORT || 4000;

// Inicia o servidor e mostra mensagem no console
app.listen(PORT, () => {
  console.log(`🚀 Servidor rodando em http://localhost:${PORT}`);
});
```

---

## 4. Arquivo `src/routes/index.js`

```js
// Importa o "Router" do Express para agrupar várias rotas
import { Router } from "express";

// Importa as rotas de usuários (definidas em src/routes/users.js)
import usersRoutes from "./users.js";

// Cria um agrupador de rotas
const router = Router();

// Rota simples de teste (GET http://localhost:4000/)
router.get("/", (req, res) => {
  // Envia uma resposta de texto
  res.send("API funcionando 🚀");
});

// Define que todas as rotas que começarem com /users
// devem ser tratadas dentro do arquivo users.js
// Exemplo: GET /users → vai para routes/users.js
router.use("/users", usersRoutes);

// Exporta o agrupador para ser usado em index.js
export default router;
```

---

## 5. Arquivo `src/middlewares/errorHandler.js`

```js
// Middleware para tratamento centralizado de erros
export function errorHandler(err, req, res, next) {
  console.error(err); // mostra no terminal para debug

  // Se o erro vier do Zod (validação de dados)
  if (err.errors) {
    return res.status(400).json({
      type: "validation",
      errors: err.errors,
    });
  }

  // Se for erro de unicidade (email duplicado, por ex.)
  if (err.code === "P2002") {
    return res.status(409).json({
      type: "unique_constraint",
      message: `O campo ${err.meta.target} já está em uso.`,
    });
  }

  // Outros erros do Prisma
  if (err.code) {
    return res.status(400).json({
      type: "prisma_error",
      code: err.code,
      message: err.message,
    });
  }

  // Erro genérico
  res.status(500).json({
    type: "server_error",
    message: "Erro interno do servidor",
  });
}
```

---

## 6. Arquivo `src/routes/users.js`

```js
// Importa o "Router" do Express
import { Router } from "express";

// Importa o Prisma Client para acessar o banco de dados
import { PrismaClient } from "@prisma/client";

// Importa o Zod para validar os dados de entrada
import { z } from "zod";

// Importa o sistema de criptografia de senha
import bcrypt from "bcryptjs";

// Cria uma instância do Prisma (conexão com o banco)
const prisma = new PrismaClient();

// Cria o agrupador de rotas específicas de "users"
const router = Router();

/*=============================================================================================
  Definição do schema de validação com Zod
  - name: string, mínimo 3 caracteres
  - email: string em formato de e-mail válido
  - password: string, mínimo 6 caracteres
=============================================================================================*/
const userSchema = z.object({
  name: z.string().min(3, "Nome deve ter no mínimo 3 caracteres"),
  email: z.string().email("Formato de e-mail inválido"),
  password: z.string().min(6, "Senha deve ter no mínimo 6 caracteres"),
});

/*=============================================================================================
  ROTA: Criar usuário (com validação e hash de senha)
  Método: POST
  URL: http://localhost:4000/users
  Corpo esperado (JSON):
  {
    "name": "Diego",
    "email": "diego@email.com",
    "password": "123456"
  }
=============================================================================================*/
router.post("/", async (req, res, next) => {
  try {
    // Valida os dados recebidos usando o schema do Zod
    const data = userSchema.parse(req.body);

    // Gera o hash da senha antes de salvar
    const hashedPassword = await bcrypt.hash(data.password, 10);

    // Cria um novo usuário no banco usando Prisma
    const user = await prisma.user.create({
      data: {
        name: data.name,
        email: data.email,
        password: hashedPassword, // salva o hash no lugar da senha em texto puro
      },
    });

    // Retorna o usuário criado
    res.json(user);
  } catch (error) {
    // Passa o erro para o middleware global tratar
    next(error);
  }
});

/*=============================================================================================
  ROTA: Listar usuários com paginação
  Método: GET
  URL: http://localhost:4000/users?page=1&limit=10
=============================================================================================*/

router.get("/", async (req, res, next) => {
  try {
    // Lê os parâmetros da URL (ou usa valores padrão)
    const page = parseInt(req.query.page) || 1;   // página atual
    const limit = parseInt(req.query.limit) || 10; // quantos por página
    const skip = (page - 1) * limit; // quantos pular

    // Busca no banco apenas o necessário
    const users = await prisma.user.findMany({
      skip,
      take: limit,
    });

    // Conta o total de usuários
    const total = await prisma.user.count();

    // Retorna em formato JSON com metadados
    res.json({
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
      data: users,
    });
  } catch (error) {
    next(error);
  }
});

/*=============================================================================================
  ROTA: Buscar usuário por ID
  Método: GET
  URL: http://localhost:4000/users/:id
=============================================================================================*/

router.get("/:id", async (req, res, next) => {
  try {
    const { id } = req.params;

    // Busca um usuário específico pelo ID
    const user = await prisma.user.findUnique({
      where: { id: parseInt(id) },
    });

    // Se não encontrar, retorna 404
    if (!user) {
      return res.status(404).json({ error: "Usuário não encontrado" });
    }

    // Retorna o usuário encontrado
    res.json(user);
  } catch (error) {
    next(error);
  }
});

/*=============================================================================================
  ROTA: Atualizar usuário (com validação e hash se senha for alterada)
  Método: PUT
  URL: http://localhost:4000/users/:id
  Corpo esperado (JSON):
  {
    "name": "Novo Nome",
    "email": "novo@email.com",
    "password": "novaSenha"
  }
=============================================================================================*/

router.put("/:id", async (req, res, next) => {
  try {
    const { id } = req.params;

    // Valida os dados recebidos
    const data = userSchema.parse(req.body);

    // Se vier senha nova, aplica hash antes de salvar
    let updateData = { ...data };
    if (data.password) {
      updateData.password = await bcrypt.hash(data.password, 10);
    }

    // Atualiza o usuário no banco
    const user = await prisma.user.update({
      where: { id: parseInt(id) },
      data: updateData,
    });

    // Retorna o usuário atualizado
    res.json(user);
  } catch (error) {
    next(error);
  }
});

/*=============================================================================================
  ROTA: Deletar usuário
  Método: DELETE
  URL: http://localhost:4000/users/:id
=============================================================================================*/

router.delete("/:id", async (req, res, next) => {
  try {
    const { id } = req.params;

    // Deleta o usuário no banco
    await prisma.user.delete({
      where: { id: parseInt(id) },
    });

    // Retorna mensagem de sucesso
    res.json({ message: "Usuário deletado com sucesso" });
  } catch (error) {
    next(error);
  }
});

// Exporta as rotas para serem usadas em routes/index.js
export default router;
```

---

## 7. Testando a API

Use Thunder Client (VS Code) ou Postman para testar.

### Criar usuário
`POST http://localhost:4000/users`
```json
{
  "name": "Diego",
  "email": "diego@email.com",
  "password": "123456"
}
```

### Listar usuários
`GET http://localhost:4000/users?page=1&limit=5`

### Buscar usuário por ID
`GET http://localhost:4000/users/1`

### Atualizar usuário
`PUT http://localhost:4000/users/1`
```json
{
  "name": "Diego Atualizado",
  "email": "novo@email.com",
  "password": "novaSenha123"
}
```

### Deletar usuário
`DELETE http://localhost:4000/users/1`

---

## 8. Próximos Passos
- Ocultar o campo `password` nas respostas.
- Implementar autenticação com JWT.
- Criar testes automatizados.
- Adicionar logs e monitoramento.
