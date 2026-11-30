# Modus Destinatio

**Sistema web de apoio à gestão de estoque e à logística interna de pequenos armazéns.**

O Modus Destinatio é um MVP acadêmico desenvolvido para organizar produtos, pedidos e operações de separação. O projeto foi avaliado em ambiente controlado e não foi implantado em uma operação real.

## Funcionalidades

- Autenticação e acesso conforme o perfil do usuário.
- Cadastro, edição e consulta de produtos e estoque.
- Criação e acompanhamento de pedidos.
- Separação de pedidos e atualização do estoque.
- Histórico de movimentações.
- Alertas de estoque mínimo e indicadores no painel.
- Consulta do quadro de auditoria das ações realizadas.
- Interface responsiva e cache de dados operacionais para consulta quando disponível.

As gravações e atualizações dependem da comunicação com a API e os serviços do Supabase. O cache operacional não representa uma fila de alterações offline para sincronização posterior.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Interface | Node.js 24.20.0 (TP02) e 22.23.4 (TP04); Next.js 16.3.4, React 19.2.4 e Tailwind CSS 4.3.0 |
| API | Python 3.14.7 (TP03) e 3.14.4 (TP04); FastAPI 0.141.1, Uvicorn 0.52.4 e Pydantic 2.13.5 |
| Banco de dados e autenticação | Supabase Cloud e PostgreSQL; SDK Python `supabase` 2.32.0 e SDK JavaScript `@supabase/supabase-js` 2.118.0 |
| Testes | `node:test` e `unittest` |

A versão mínima de Node.js indicada pela documentação do Next.js é 20.9. Consulte os [requisitos oficiais do Next.js](https://nextjs.org/docs/app/getting-started/installation).

## Requisitos para executar

- Node.js 20.9 ou superior e npm.
- Python 3.14.7 no TP03 e 3.14.4 no TP04.
- Um projeto Supabase configurado conforme a seção **Banco de dados Supabase**.
- Credenciais do Supabase configuradas localmente para o frontend e para a API.

## Banco de dados Supabase

O banco usa PostgreSQL no Supabase Cloud. O esquema identificado no projeto contém as seguintes tabelas:

| Esquema | Tabela | Campos principais e relações |
|---|---|---|
| `public` | `products` | `id`, `name`, `quantity`, `min`, `max`, `unit_price`, `active`, `created_at`, `updated_at` |
| `public` | `orders` | `id`, `supplier`, `operation`, `status`, `order_date`, `total`, `created_at`, `stock_applied`, `customer` |
| `public` | `order_items` | `id`, `order_id`, `product_id`, `product`, `quantity`, `unit_price`; chaves estrangeiras para `orders.id` e `products.id` |
| `public` | `stock_movements` | `id`, `product_id`, `delta`, `previous_quantity`, `new_quantity`, `created_at`; chave estrangeira para `products.id` |
| `public` | `profiles` | `id`, `name`, `role`, `status`, `created_at`; `id` referencia `auth.users.id` |
| `public` | `activity_logs` | `id`, `occurred_at`, `actor_id`, `actor_role`, `action`, `entity_type`, `entity_id`, `request_id`, `details` |
| `private` | `admin_creation_requests` | `request_id`, `actor_id`, `created_at`; registra solicitações de criação de conta administrativa |

### Controle de acesso e rotinas

- O RLS está ativado nas tabelas públicas. A única política identificada permite que um usuário autenticado consulte o próprio registro em `profiles` (`auth.uid() = id`). As demais tabelas públicas não têm políticas RLS; as operações são feitas pelo backend e pelas funções RPC autorizadas.
- `service_role` é usado somente no backend e nunca deve ser incluído em variáveis `NEXT_PUBLIC_*`. As funções administrativas e de auditoria são concedidas ao `service_role`; as funções internas do esquema `private` e a tabela `private.admin_creation_requests` ficam restritas a `postgres`.
- `products`, `orders`, `order_items` e `profiles` têm privilégios de tabela para `anon`, `authenticated`, `service_role` e `postgres`. `stock_movements` tem privilégios para `service_role` e `postgres`; `activity_logs` e `private.admin_creation_requests`, para `postgres`. As permissões de tabela e o RLS atuam em conjunto: o RLS nega operações sobre linhas quando não há política aplicável. `TRUNCATE` não é filtrado por RLS e não é uma operação oferecida pela Data API padrão do Supabase.
- Gatilhos bloqueiam `UPDATE` e `DELETE` em `activity_logs` e `stock_movements`. A consulta do banco não identificou gatilho para `TRUNCATE`; portanto, essa operação não é descrita aqui como bloqueada por esses gatilhos.
- As chaves estrangeiras e restrições incluem: quantidades positivas nos itens de pedido; quantidades de estoque não negativas; vínculo de `profiles.id` com `auth.users.id`; vínculo de itens com pedidos e produtos; vínculo de movimentações com produtos.

### Passos para preparar o projeto Supabase

1. Crie um projeto no Supabase e configure a autenticação por e-mail e senha e o segundo fator TOTP para administradores.
2. Crie as tabelas e os vínculos descritos acima. A ordem precisa respeitar as dependências: `products` e `orders` antes de `order_items`; `products` antes de `stock_movements`; e o Supabase Auth antes de `profiles`.
3. Ative RLS nas tabelas do esquema `public` e configure a política de leitura do próprio perfil em `profiles`. Não crie políticas adicionais sem revisar as regras de autorização do backend.
4. Configure as funções RPC, funções internas e gatilhos de auditoria antes de iniciar a aplicação. Os arquivos em `supabase/migrations/` contêm rotinas relacionadas à auditoria, mas incluem avisos como **REVIEW DRAFT ONLY**, **REVIEW REQUIRED** e **NOT EXECUTED**. Eles dependem do esquema e de funções principais preexistentes; não são, por si só, uma instalação completa de um banco vazio. Revise-os em um projeto de teste antes de aplicar.
5. Configure as variáveis de ambiente indicadas a seguir. Mantenha a chave privada do Supabase somente no backend.

**Limite de reprodução:** o repositório ainda não contém um script único de instalação limpa que crie todo o esquema e todas as funções principais do banco. As informações desta seção descrevem a configuração observada; para reconstruir um projeto vazio, é necessário consolidar e revisar um arquivo SQL inicial completo.

## Diagramas e fontes

As imagens dos artefatos estão em `docs/Artefatos/`. Os arquivos-fonte PlantUML ainda não foram incluídos: serão adicionados após a revisão dos diagramas para evitar publicar fontes de versões incompletas.

## Protótipo de interface

[Visualizar o protótipo no Figma](https://www.figma.com/design/SvuKkjjMVlk8gfKqIV0kSN/TCC---Prototipa%C3%A7%C3%A3o?node-id=0-1&t=4wtqBYymIYi2rAKY-1)

## Configuração local

Não publique chaves, tokens ou arquivos `.env` no repositório. O `.gitignore` do projeto já ignora arquivos `.env*`.

### Frontend

Crie `.env.local` na raiz do projeto:

```env
NEXT_PUBLIC_SUPABASE_URL=https://<identificador-do-projeto>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<chave-publicavel-do-supabase>
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

A chave `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` é usada pelo cliente do Supabase no navegador. Não coloque nela uma chave privada ou administrativa.

### Backend

Crie `.env` na raiz do projeto:

```env
SUPABASE_URL=https://<identificador-do-projeto>.supabase.co
SUPABASE_KEY=<chave-privada-do-backend>
SUPABASE_JWT_ALGORITHM=ES256
SUPABASE_JWT_AUDIENCE=authenticated
SUPABASE_JWT_ISSUER=https://<identificador-do-projeto>.supabase.co/auth/v1
```

`SUPABASE_KEY` é utilizada somente no backend. Mantenha-a em segredo. Se a configuração de autenticação usar `HS256`, também será necessário configurar `SUPABASE_JWT_SECRET`; com `ES256`, a validação usa as chaves públicas do emissor configurado.

## Como executar

Clone o repositório e entre na pasta:

```powershell
git clone https://github.com/AlyssonHendryk/Modus-Destinatio.git
cd Modus-Destinatio
```

### 1. Instalar as dependências do frontend

```powershell
npm ci
```

### 2. Preparar e iniciar a API

Em um PowerShell, crie e ative um ambiente virtual:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Inicie a API:

```powershell
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

A documentação interativa da API fica disponível em:

```text
http://127.0.0.1:8000/docs
```

### 3. Iniciar o frontend

Em outro PowerShell, na raiz do projeto:

```powershell
npm run dev
```

Acesse:

```text
http://localhost:3000
```

## Testes automatizados

Na raiz do projeto, execute os testes JavaScript:

```powershell
node --test tests/*.test.mjs
```

Com o ambiente virtual Python ativado, execute os testes do backend:

```powershell
python -m unittest discover -s tests -p "test_*.py" -v
```

Os testes do backend utilizam dependências simuladas; não substituem a validação de uma conexão real com o Supabase.

## Compilar para produção

```powershell
npm run build
```

Para iniciar a versão compilada localmente:

```powershell
npm start
```

## Estrutura principal

```text
.
├── docs/             # Documentação e artefatos do projeto
├── src/              # Aplicação frontend
├── tests/            # Testes automatizados
├── admin_users.py    # Rotas administrativas da API
├── api_auth.py       # Autenticação e autorização da API
├── main.py           # Aplicação FastAPI
├── package.json      # Dependências e comandos do frontend
└── requirements.txt  # Dependências do backend
```

## Contexto acadêmico

Projeto desenvolvido como Trabalho de Graduação do curso de Análise e Desenvolvimento de Sistemas. O controle de lotes e datas de validade não integra a versão atual do MVP.
