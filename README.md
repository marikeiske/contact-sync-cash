# Contact Sync Cash

A Portuguese-language contact management prototype with salary conversion and browser-local persistence, built using React, TypeScript, Vite, Tailwind CSS and shadcn/ui.

## Features

- Create, edit, delete and search contacts by name, email or phone.
- Paginated contact list and optional photo upload.
- Salary values in BRL, USD and EUR through a currency service.
- Contact count and average salary summaries.
- Loading states, error handling and notifications.

## Architecture

- `src/pages/ContactManager.tsx`: management interface.
- `src/hooks/useContatos.ts`: contact operations, search and pagination.
- `src/services/storageService.ts`: persistence using browser localStorage.
- `src/services/currencyService.ts`: currency conversion.

## Run locally

```sh
npm install
npm run dev
```

Use the local URL printed by Vite. Run `npm run lint` for linting and `npm run build` for a production bundle.

## Limitations

SQLite is simulated using localStorage; prepared statements and transaction methods are illustrative rather than real SQL execution or atomic transactions. Browser-local storage is not suitable for sensitive production contact or salary data. Use synthetic records for demonstrations. Real database integration, privacy controls and automated verification are potential next steps.

Originally scaffolded with Lovable.
