# NutriVision

App web mobile-first que analisa fotos de refeições com Claude e estima calorias e macronutrientes. Inclui metas, histórico com gráficos e edição manual. É a versão ativa do NutriVision.

## Estrutura
- `app/api/analyze-food/route.ts`: chama a Anthropic (structured output via zod). O modelo padrão é `claude-haiku-4-5`, trocável por `ANTHROPIC_MODEL`. **Não use `tool_choice` forçado**: retorna 400 em modelos novos.
- `app/api/meals/`, `meals/stats/`, `profile/`: CRUD no Supabase.
- `app/components/features/`: câmera, histórico, cards e gráficos (Recharts), perfil. Componentes base em `app/components/ui/`.
- `lib/`: `db.ts` (Supabase), `env.ts` (validação de env com zod, sem vazar valores), `image.ts` (sharp), `rate-limit.ts`, `nutrition.ts`, `api.ts`.
- `supabase/schema.sql`: schema do banco.

## Comandos
`npm run dev` (usa `--webpack`), `npm run build`, `npm start`. Não há testes. Verifique com `npx tsc --noEmit` e `npm run build`.

## Ambiente (`.env`, veja `.env.example`)
`ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (só no servidor), `APP_CODE` (código de acesso à análise de fotos; vazio desliga, veja `lib/app-code.ts`).

## Regras (veja `tasks/lessons.md`)
- Ao mudar o status ou o corpo de uma rota, revise todos os `fetch` dela e garanta `if (!r.ok)` antes do `json()`. Teste a UI com o backend falhando.
- Há um hook que bloqueia qualquer comando Bash cujo texto contenha o padrão de remoção recursiva forçada, inclusive dentro de heredoc. Deixe remoções de pasta para o usuário fazer manualmente.
- Plano em `tasks/todo.md`, lições em `tasks/lessons.md`.
