# GastoZero - Controle Inteligente de Gastos

Sistema financeiro pessoal com front-end React/Vite e back-end ASP.NET Core Web API. O projeto foi estruturado para o PIM III com arquitetura em camadas, Entity Framework Core, SQL Server, autenticacao por token e relatorios financeiros.

## Analise do front-end

Telas identificadas:

- Login: email e senha.
- Cadastro: nome completo, email, senha e confirmacao.
- Dashboard: resumo mensal, total de gastos, maior categoria, quantidade de transacoes, grafico por categoria e transacoes recentes.
- Nova transacao: tipo (`expense` ou `income`), valor, categoria, data e descricao.
- Meus gastos: busca por descricao, filtro por categoria, tipo e periodo, exclusao de transacao.
- Relatorios: evolucao mensal, comparacao entre mes atual e mes anterior, insights e graficos.

Tipos de dados extraidos:

- Usuario: nome, email e senha protegida.
- Gasto/transacao: tipo, valor, categoria, descricao e data.
- Categoria: nome e tipo.
- MetaFinanceira: limite mensal opcional para controle academico/analitico.

## Tecnologias

- Front-end: React, Vite, TypeScript, Recharts, Tailwind.
- Back-end: ASP.NET Core 8, C#.
- Banco: SQL Server com Entity Framework Core.
- Seguranca: BCrypt para hash de senha e JWT Bearer.
- Arquitetura: Controllers, Services, Repositories, Models e Data.

## Estrutura

```text
backend/GastoZero.Api/
  Controllers/
  Data/
  Extensions/
  Middleware/
  Migrations/
  Models/
    DTOs/
  Repositories/
  Services/
  Sql/
src/app/
  pages/
  components/
  services/api.ts
```

## Como executar

1. Instale ou aponte para uma instancia SQL Server/LocalDB e configure o banco em `backend/GastoZero.Api/appsettings.json`.

Padrao:

```json
"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=GastoZeroDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
```

2. Crie o banco por script SQL:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -i backend/GastoZero.Api/Sql/001_InitialCreate.sql
```

Ou aplique a migration inicial com `dotnet-ef`:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.4
dotnet ef database update --project backend/GastoZero.Api/GastoZero.Api.csproj
```

3. Execute a API:

```powershell
dotnet restore backend/GastoZero.Api/GastoZero.Api.csproj --configfile NuGet.Config
dotnet run --project backend/GastoZero.Api/GastoZero.Api.csproj --urls http://localhost:5079
```

4. Configure o front:

```powershell
copy .env.example .env
npm install
npm run dev
```

O front usa `VITE_API_URL=http://localhost:5079/api`.

## Endpoints principais

Autenticacao e usuarios:

- `POST /api/usuarios/registrar`
- `POST /api/usuarios/login`
- `GET /api/usuarios/me`
- `PUT /api/usuarios/me`
- `PUT /api/usuarios/me/senha`
- `DELETE /api/usuarios/me`

Gastos/transacoes:

- `GET /api/gastos?searchTerm=&category=&type=&startDate=&endDate=`
- `GET /api/gastos/{id}`
- `POST /api/gastos`
- `PUT /api/gastos/{id}`
- `DELETE /api/gastos/{id}`

Categorias:

- `GET /api/categorias?type=expense`
- `POST /api/categorias`
- `PUT /api/categorias/{id}`
- `DELETE /api/categorias/{id}`

Relatorios:

- `GET /api/relatorios/dashboard?month=&year=`
- `GET /api/relatorios/financeiro?startDate=&endDate=`
- `GET /api/relatorios/insights`

Metas financeiras:

- `GET /api/metas-financeiras?mes=&ano=`
- `POST /api/metas-financeiras`
- `PUT /api/metas-financeiras/{id}`
- `DELETE /api/metas-financeiras/{id}`

Rotas protegidas exigem:

```http
Authorization: Bearer {token}
```

## Contrato compativel com o front

Cadastro:

```json
{
  "name": "Joao Silva",
  "email": "joao@email.com",
  "password": "123456",
  "confirmPassword": "123456"
}
```

Login:

```json
{
  "email": "joao@email.com",
  "password": "123456"
}
```

Transacao:

```json
{
  "type": "expense",
  "amount": 59.9,
  "category": "Alimentação",
  "description": "Almoco no restaurante",
  "date": "2026-05-03T00:00:00.000Z"
}
```

Resposta padrao:

```json
{
  "success": true,
  "message": "Operacao realizada com sucesso.",
  "data": {},
  "errors": []
}
```

## Modelagem

- `Usuario` possui varias `Categorias`, varios `Gastos` e varias `MetasFinanceiras`.
- `Categoria` pertence a um usuario e pode estar vinculada a muitos gastos.
- `Gasto` pertence a um usuario e a uma categoria.
- `MetaFinanceira` pertence a um usuario e pode ser geral ou ligada a uma categoria.

Constraints principais:

- Email unico em `Usuarios`.
- Categoria unica por usuario, nome e tipo.
- Valor de gasto maior que zero.
- Tipo de transacao restrito a despesa ou receita.
- Mes entre 1 e 12 e ano entre 2000 e 2100 em metas.

## Funcionalidades PIM III

- CRUD completo de usuario, gasto, categoria e meta financeira.
- Registro e login com senha hasheada.
- Protecao de rotas por JWT.
- Filtro por periodo, categoria, tipo e texto.
- Total de gastos por mes.
- Categoria mais utilizada e categoria com maior impacto financeiro.
- Relatorio financeiro mensal.
- Media de gastos.
- Comparacao entre meses.
- Previsao simples de tendencia com base nos ultimos meses.
- Mensagens analiticas como "Você gastou mais este mês" e "Categoria com maior impacto".

## Decisoes tecnicas

A camada Controller somente recebe requisicoes HTTP e delega trabalho. Services concentram regras de negocio e validacoes. Repositories isolam consultas EF Core. DTOs separam o modelo interno do contrato JSON consumido pelo React.

O back-end aceita os nomes usados no front (`type`, `amount`, `category`, `description`, `date`) para reduzir retrabalho de UI. Categorias padrao sao criadas automaticamente no cadastro do usuario, preservando as opcoes exibidas na tela de nova transacao.

## Atendimento academico

- Engenharia de Software: separacao de responsabilidades, camadas claras, validacao, tratamento de erros e padronizacao de respostas.
- Banco de Dados: modelagem relacional, chaves estrangeiras, indices, constraints, script SQL e migration.
- Programacao Orientada a Objetos: entidades com relacionamentos, services com regras de negocio e interfaces para repositorios.
- UX/UI: endpoints foram desenhados a partir dos formularios e filtros existentes no front.
- Analise de Dados: relatorios, medias, comparacao mensal, categoria de maior impacto e tendencia simples.

## Verificacao realizada

- `dotnet build backend/GastoZero.Api/GastoZero.Api.csproj --no-restore`
- `npm run build`
- `GET http://localhost:5079/health`
