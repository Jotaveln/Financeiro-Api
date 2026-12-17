# Financeiro-Api

Aplicação web para organização de finanças pessoais, com API em ASP.NET Core e interface em Next.js. O projeto reúne autenticação, gestão de movimentações e módulos financeiros em uma única aplicação.

<p align="center">
  <a href="https://financeiro-api-frontend.vercel.app">Abrir aplicação</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white" alt=".NET 10" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-10-512BD4?logo=dotnet&logoColor=white" alt="ASP.NET Core 10" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
  <img src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/JavaScript-ES- F7DF1E?logo=javascript&logoColor=000" alt="JavaScript" />
</p>

## Visão geral

O Financeiro-Api permite acompanhar contas, receitas, despesas e outros compromissos financeiros. A aplicação foi desenvolvida como projeto de portfólio, com foco em organização por camadas, regras de negócio, persistência relacional, autenticação e separação dos dados por usuário.

## Funcionalidades

- **Autenticação e conta:** cadastro, login, renovação de sessão, logout e gerenciamento de perfil.
- **Movimentações:** contas, categorias, receitas, despesas e transferências.
- **Cartões:** compras, parcelamento, faturas e pagamentos.
- **Planejamento:** orçamentos, metas financeiras e contribuições.
- **Outros módulos:** investimentos, dívidas e assinaturas.
- **Acompanhamento:** dashboard, relatórios, pesquisa e exportação de transações em CSV.

## Tecnologias

| Área | Tecnologias |
| --- | --- |
| Backend | C#, .NET 10, ASP.NET Core Web API |
| Persistência | Entity Framework Core, PostgreSQL, Npgsql |
| Autenticação | ASP.NET Core Identity, JWT e refresh tokens |
| Frontend | JavaScript, Next.js 15, React 19 |
| Interface e dados | Tailwind CSS, React Query, Recharts |
| Testes | xUnit, Vitest e Testing Library |
| Ambiente | Docker Compose |

## Organização do projeto

A solução está dividida em camadas no backend e mantém o frontend como aplicação independente.

```text
Financeiro-Api/
├── backend/
│   ├── src/
│   │   ├── Financeiro.Api/             # Endpoints e composição da aplicação
│   │   ├── Financeiro.Application/     # Contratos e casos de aplicação
│   │   ├── Financeiro.Domain/          # Entidades e regras de domínio
│   │   └── Financeiro.Infrastructure/ # EF Core, Identity e persistência
│   └── tests/
│       ├── Financeiro.UnitTests/
│       └── Financeiro.IntegrationTests/
├── frontend/                           # Aplicação Next.js
├── docs/                               # Arquitetura, API, dados e operação
├── scripts/
├── docker-compose.yml
└── Financeiro-Api.sln
```

Mais detalhes estão em [docs/architecture.md](docs/architecture.md) e [docs/data-model.md](docs/data-model.md).

## Executar localmente

### Pré-requisitos

- .NET SDK 10
- Node.js 24 ou compatível com o projeto
- PostgreSQL 17 ou Docker Desktop
- Git

### 1. Clonar o repositório

```bash
git clone https://github.com/Jotaveln/Financeiro-Api.git
cd Financeiro-Api
```

### 2. Configurar o backend

Inicie um PostgreSQL local e configure as variáveis de ambiente da API. Exemplo em PowerShell:

```powershell
$env:ConnectionStrings__Postgres = "Host=localhost;Port=5432;Database=financeiro;Username=financeiro;Password=SUA_SENHA"
$env:Jwt__Key = "substitua-por-uma-chave-aleatoria-com-mais-de-32-caracteres"
$env:Jwt__Issuer = "Financeiro.Api"
$env:Jwt__Audience = "Financeiro.Web"
$env:Auth__CookieSameSite = "Lax"
$env:Cors__Origins__0 = "http://localhost:3000"
```

Restaure as ferramentas, aplique as migrations e inicie a API:

```powershell
dotnet restore Financeiro-Api.sln
dotnet tool restore
dotnet ef database update --context FinanceiroDbContext --project backend/src/Financeiro.Infrastructure/Financeiro.Infrastructure.csproj --startup-project backend/src/Financeiro.Api/Financeiro.Api.csproj
dotnet run --project backend/src/Financeiro.Api/Financeiro.Api.csproj --urls http://localhost:8080
```

Em Development, o Swagger fica disponível em `http://localhost:8080/swagger`. Os health checks são `/health/live` e `/health/ready`.

### 3. Configurar o frontend

Crie `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
NEXT_PUBLIC_DEMO_MODE=false
```

Instale as dependências e inicie o Next.js:

```powershell
cd frontend
npm ci
npm run dev
```

A interface ficará disponível em `http://localhost:3000`.

> O modo de demonstração é opcional e pode ser ativado com `NEXT_PUBLIC_DEMO_MODE=true`. Nesse modo, os dados demonstrativos não representam persistência no backend.

### Executar com Docker

O Docker Compose disponibiliza a API e o PostgreSQL. Copie o arquivo de exemplo, ajuste os valores locais e suba os serviços:

```powershell
Copy-Item .env.example .env
docker compose up --build
```

Não reutilize os valores de exemplo em produção. O frontend pode ser iniciado separadamente conforme as instruções acima.

## Testes e validações

Backend:

```powershell
dotnet test Financeiro-Api.sln --configuration Release
```

Frontend:

```powershell
cd frontend
npm ci
npm run lint
npm test -- --run
npm run build
```

Os testes de integração que dependem de PostgreSQL/Docker precisam de um ambiente de teste configurado. Não utilize uma conexão de produção para executá-los.

## Segurança

O projeto utiliza ASP.NET Core Identity para gerenciamento de usuários, JWT para autenticação da API e refresh tokens armazenados como hash e rotacionados. Os registros financeiros são associados ao usuário autenticado, com filtros de consulta e validações para reduzir o risco de acesso cruzado entre contas.

Credenciais, chaves JWT e strings de conexão reais devem ser configuradas por variáveis de ambiente ou pelo gerenciador de segredos do provedor. Nunca publique esses valores no repositório.

Consulte [docs/security.md](docs/security.md) para conhecer os controles e os pontos que ainda exigem validação.

## Documentação

- [Arquitetura](docs/architecture.md)
- [Modelo de dados](docs/data-model.md)
- [Referência da API](docs/api.md)
- [Segurança](docs/security.md)
- [Deploy](docs/deployment.md)
- [Backup e recuperação](docs/backup-recovery.md)

## Escopo atual

O projeto continua em evolução. Algumas limitações conhecidas:

- Os preços de investimentos são informados manualmente; não há integração com provedores de cotação.
- O preview de CSV permite analisar o arquivo, mas a importação persistente ainda não está implementada.
- Preferências granulares de notificações ainda não são persistidas.
- A validação ponta a ponta depende de ambiente PostgreSQL e dos serviços de infraestrutura configurados.

O sistema é um projeto de portfólio e não deve ser utilizado como serviço financeiro ou para armazenar dados bancários reais.
