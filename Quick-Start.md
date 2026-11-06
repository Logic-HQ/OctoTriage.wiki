Use code of this repository with caution.


### Prerequisites

• Node.js 18+ installed.
• A GitHub OAuth Application configured for your local development.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Logic-HQ/OctoTriage.git
// or
git clone git@github.com:Logic-HQ/OctoTriage.git
cd octotriage
```

2. Configure environment variables:
   - Required app secrets: `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`
``` bash
cp .dot_env .env

```
Open .env and fill in your GitHub Client ID and your serverless token-exchange proxy URL.

3. Install dependencies:

```bash
npm install -g pnpm
pnpm approve-builds esbuild
```
4. Build
```bash
pnpm run build
```

## Run & Operate
```bash
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/octotriage run dev` — run the OctoTriage web app (port 3001)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
```

## Launch development server: 

This work in progress.

It considered to be as:

```bash
npm run dev
```
