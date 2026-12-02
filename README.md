# GymDesk

Sistema web acadêmico de gerenciamento das academias **Muscle Power** e **Muscle Evolution**.

> **Projeto acadêmico e demonstrativo.** Todos os dados exibidos são fictícios. O backend local não está preparado para hospedagem pública (veja [Limitações de segurança](#limitações-de-segurança)).

Projeto desenvolvido como protótipo funcional, com foco em simplicidade, organização e facilidade de manutenção. Permite gerenciar alunos, matrículas, mensalidades, pagamentos e regras de acesso por meio de uma interface administrativa e um portal do aluno.

---

## Funcionalidades

**Área administrativa:**
- Dashboard com indicadores gerais (alunos ativos, matrículas, pagamentos, atrasos).
- Cadastro, edição, inativação e reativação de alunos.
- Criação e inativação de matrículas com geração automática de mensalidades.
- Consulta de mensalidades com filtros e registro manual de pagamentos.
- Verificação de acesso por aluno e unidade com simulação de data/horário.
- Criação de contas de acesso para alunos.

**Portal do aluno:**
- Visão geral da matrícula, situação financeira e status de acesso.
- Consulta de mensalidades e histórico de pagamentos.
- Regras de acesso às unidades.

**Autenticação e segurança:**
- Login com sessões HTTP-only.
- Perfis de administrador e aluno com controle de acesso no backend.
- Troca de senha obrigatória no primeiro acesso.
- Senhas armazenadas com hash bcrypt.

---

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + Vite |
| Estilização | Tailwind CSS |
| Backend | Node.js + Express |
| Banco de dados | SQLite via better-sqlite3 |
| Ícones | Lucide React |

---

## Estrutura do projeto

```
gymdesk/
├── client/                  # Frontend React + Vite
│   └── src/
│       ├── components/      # Componentes reutilizáveis (Button, Table, Alert, etc.)
│       ├── demo/            # Módulo do modo demonstrativo (mock API + dados)
│       ├── lib/             # Utilitários compartilhados (apiFetch centralizado)
│       ├── pages/
│       │   ├── admin/       # Dashboard, Students, Payments, Rules
│       │   └── student/     # Home, Finance, Rules
│       ├── App.jsx          # Roteamento e controle de sessão
│       ├── Login.jsx        # Tela de login
│       └── ChangePassword.jsx
├── server/                  # Backend Node.js + Express
│   └── src/
│       ├── database/        # Conexão SQLite, schema, seeds
│       ├── middleware/       # Autenticação e autorização
│       └── routes/          # Endpoints da API REST
├── database/                # Arquivo SQLite (não versionado)
├── docs/                    # Documentação complementar
└── package.json
```

---

## Instalação e execução local

### Pré-requisitos

- Node.js 18 ou superior.
- npm.

### Instalar dependências

```bash
npm run install:all
```

### Configurar o backend

```bash
cp server/.env.example server/.env
```

O arquivo `server/.env` contém:

```
PORT=3001
DB_PATH=database/gymdesk.db
NODE_ENV=development
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=troque-esta-senha
```

| Variável | Descrição |
|---|---|
| `PORT` | Porta do backend (padrão `3001`). |
| `DB_PATH` | Caminho do arquivo SQLite, relativo à raiz do projeto. |
| `NODE_ENV` | Ambiente de execução. |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Conta de administrador criada na primeira execução. Os valores do exemplo são demonstrativos: **defina os seus no `server/.env`**. |

O banco de dados SQLite é criado automaticamente na primeira execução, com o schema, as unidades e os planos. A conta de administrador só é criada se `ADMIN_EMAIL` e `ADMIN_PASSWORD` estiverem definidos e a conta ainda não existir; caso contrário, o servidor exibe um aviso no console. Alterar essas variáveis depois não modifica uma conta já criada.

### Executar em desenvolvimento

```bash
npm run dev
```

Inicia o frontend em `http://localhost:5173` e o backend em `http://localhost:3001`.

Se as portas estiverem ocupadas por processos anteriores:

```bash
npm run dev:clean
```

### Inserir dados de demonstração

Para popular o banco com alunos fictícios:

```bash
node server/src/database/seed-demo.js
```

Esse script limpa os dados de alunos existentes e insere 6 alunos fictícios com cenários variados (senha `senha123`). Use apenas em banco local de desenvolvimento. O administrador do modo local é o definido em `ADMIN_EMAIL`/`ADMIN_PASSWORD`; `admin@email.com` / `admin123` existe somente no modo demonstrativo.

---

## Modo demonstrativo (frontend-only)

O GymDesk possui um modo demonstrativo que funciona inteiramente no navegador, sem depender do backend ou do banco de dados. Nesse modo, todos os dados são mantidos em memória e as chamadas à API são simuladas por um módulo de mock.

### Diferenças entre os modos

| Aspecto | Modo local | Modo demonstrativo |
|---|---|---|
| Backend e banco | Express + SQLite | Não utilizados |
| Dados | Persistidos no SQLite | Em memória, reiniciados ao recarregar |
| Administrador | Definido no `server/.env` | `admin@email.com` / `admin123` |
| Ativação | `npm run dev` | `VITE_DEMO=true` |

### Executar localmente

Linux/macOS (bash):

```bash
cd client
VITE_DEMO=true npx vite
```

Windows (PowerShell):

```powershell
cd client
$env:VITE_DEMO = "true"; npx vite
```

Windows (cmd):

```bat
cd client
set VITE_DEMO=true && npx vite
```

### Gerar build para publicação

Use a mesma variável `VITE_DEMO=true` (sintaxe do seu terminal) antes de `npx vite build`:

```bash
cd client
VITE_DEMO=true npx vite build
```

O resultado em `client/dist/` pode ser publicado em qualquer serviço de hospedagem de sites estáticos (Vercel, Netlify, etc.). O arquivo `client/vercel.json` já contém a configuração de SPA para Vercel.

Para mais detalhes, consulte [docs/modo-demonstracao.md](docs/modo-demonstracao.md).

---

## Contas de demonstração

> **Atenção:** `admin123` e `senha123` são credenciais **exclusivas do modo demonstrativo**, associadas a dados fictícios. Nunca as utilize em ambientes reais ou de produção.

Os alunos estão disponíveis no modo demonstrativo (`VITE_DEMO=true`) e, no modo local, após executar o `seed-demo.js`. A conta `admin@email.com` / `admin123` existe apenas no modo demonstrativo.

| Perfil | E-mail | Senha | Cenário |
|---|---|---|---|
| Administrador | admin@email.com | admin123 | Acesso completo |
| Aluno | lucas.ferreira@email.com | senha123 | Power Semestral, ativo, em dia |
| Aluno | beatriz.oliveira@email.com | senha123 | Evolution Anual, ativa, em dia |
| Aluno | rafael.mendes@email.com | senha123 | Power Mensal, ativo, mensalidade em aberto |
| Aluno | juliana.costa@email.com | senha123 | Evolution Trimestral, ativa, em dia |
| Aluno | thiago.almeida@email.com | senha123 | Power Anual, inativo, histórico preservado |
| Aluno | mariana.lopes@email.com | senha123 | Sem matrícula, primeiro acesso (troca de senha obrigatória) |

---

## Unidades

**Muscle Power** — Planos: mensal (R$ 60), semestral (R$ 55/mês) e anual (R$ 50/mês).

**Muscle Evolution** — Planos: mensal (R$ 100), trimestral (R$ 95/mês), semestral (R$ 90/mês) e anual (R$ 85/mês).

---

## Documentação complementar

- [Guia de uso](docs/guia-de-uso.md) — Como utilizar as funcionalidades do sistema.
- [Regras de negócio](docs/regras-de-negocio.md) — Planos, matrículas, mensalidades e regras de acesso.
- [Modo demonstrativo](docs/modo-demonstracao.md) — Configuração e funcionamento do modo frontend-only.

---

## Limitações de segurança

O GymDesk é um protótipo acadêmico para execução local. Pontos conhecidos:

- O backend **não está preparado para hospedagem pública**: a origem do CORS é fixa em `http://localhost:5173` e o cookie de sessão não usa a flag `secure`.
- Não há limite de tentativas de login, cabeçalhos de segurança adicionais (ex.: helmet) nem proteção CSRF dedicada (o cookie usa `sameSite=lax`).
- Sessões expiradas não são removidas automaticamente do banco.
- A validação dos dados recebidos pela API é básica.
- No modo demonstrativo, a autenticação é simulada no navegador e as credenciais são públicas.
- A fonte Inter é carregada do Google Fonts.

---

## Limitações do protótipo

- Não há pagamentos online nem integração bancária.
- Não há envio automático de e-mails ou notificações.
- Não há integração com catracas ou equipamentos físicos.
- Não há gerenciamento de treinos.
- Não há aplicativo mobile dedicado.
- A recuperação de senha é feita presencialmente na recepção.
- Os planos são predefinidos e não podem ser alterados pela interface.
- Não existem juros ou multas por atraso.
