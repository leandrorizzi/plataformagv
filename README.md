# Welcome to your Lovable project

[![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)

## Project info

**URL**: https://lovable.dev/projects/50f497dd-a7f3-4f9b-8fa4-5249bb16728c

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/50f497dd-a7f3-4f9b-8fa4-5249bb16728c) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/50f497dd-a7f3-4f9b-8fa4-5249bb16728c) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/tips-tricks/custom-domain#step-by-step-guide)

## Como rodar localmente

```sh
npm ci
npm run typecheck
npm run lint
npm run build
npm run dev
```

## Variáveis de ambiente (.env)
- O build não exige variáveis obrigatórias neste projeto.
- Opcional (frontend): defina VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY (veja .env.example) se quiser externalizar o Supabase.
- Para geração de tipos do Supabase (local/CI), serão necessários:
  - SUPABASE_PROJECT_ID: ID do projeto (ex.: tqpqceeshlolysernblc)
  - SUPABASE_ACCESS_TOKEN: token pessoal do Supabase (NÃO commitar; use GitHub Secrets no CI)

## Como roda no CI
- Disparo em push e pull_request para todas as branches
- Node 20.x com cache do npm
- Etapas: npm ci, npx tsc -p tsconfig.ci.json --noEmit, npx eslint . --ext .ts,.tsx --max-warnings=0, npm run build
- Opcional: geração de tipos do Supabase antes do typecheck (step já adicionado porém comentado até configurar os secrets)
- Em caso de falha, os logs são publicados como artifact (ci-logs)

## Geração de tipos do Supabase
- Localmente:
  ```sh
  # Requer login no Supabase CLI (npx supabase login) OU SUPABASE_ACCESS_TOKEN exportado
  export SUPABASE_PROJECT_ID=tqpqceeshlolysernblc # ajuste conforme seu projeto
  npx supabase@latest gen types typescript \
    --project-id "$SUPABASE_PROJECT_ID" \
    --schema public \
    > src/lib/supabase/types.ts
  ```
- No CI (GitHub Actions):
  - Defina os secrets SUPABASE_PROJECT_ID e SUPABASE_ACCESS_TOKEN no repositório
  - Descomente o passo "Generate Supabase types" no arquivo .github/workflows/ci.yml
