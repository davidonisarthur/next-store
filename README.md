# store

Next.js 16 app (App Router) with Tailwind CSS 4, shadcn/ui (base-ui) and Phosphor icons.

## Requirements

- Node.js 20+
- pnpm 12 (the project uses `pnpm-lock.yaml`; do not use npm or yarn)

## Scripts

```bash
pnpm install   # install dependencies
pnpm dev       # start the dev server on http://localhost:3000
pnpm build     # production build
pnpm start     # serve the production build
pnpm lint      # run ESLint
```

## Adding UI components

```bash
pnpm dlx shadcn@latest add <component>
```

Components are generated into `src/components/ui`. Config lives in `components.json`.

## Notes

- `AGENTS.md` is generated/maintained by `next dev`; keep its managed blocks.
- Fonts are loaded with `next/font` (Geist, Geist Mono, JetBrains Mono) in `src/app/layout.tsx`.
