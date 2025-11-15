# Backend Serve (Express + TypeORM + PostgreSQL)

Instruções rápidas:

1. Copie `.env.example` para `.env` e ajuste as variáveis.
2. Instale dependências:

```powershell
cd c:/Users/ogaki/Desktop/PROJETOS/BACKEND_SERVE
npm install
```

3. Rodar em modo desenvolvimento:

```powershell
npm run dev
```

Estrutura criada:

- `src/data-source.ts` - configuração do TypeORM
- `src/index.ts` - inicializador do app
- `src/app.ts` - Express app e rotas
- `src/entity/User.ts` - entidade de exemplo
- `src/routes/users.ts` - rota `GET /users`
