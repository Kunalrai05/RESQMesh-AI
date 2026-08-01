# ResQMesh AI

Interactive, offline-first emergency response prototype for competition demonstrations. It simulates a local mesh network, AI incident prioritization, volunteer coordination, resource visibility, and a responder control room without requiring a backend.

## Run locally

```bash
npm install
npm run dev
```

Use `npm run build` to create a production bundle.

## Demo path

Open the application, complete onboarding, then select **Start Live Demo**. The one-minute scripted sequence moves through network loss, local mesh activation, SOS routing, AI processing, volunteer assignment, hospital notification, and incident stabilization.

## Architecture

- `src/app/App.tsx` — application shell, routing, feature views, and presentation components.
- `src/store/useResQStore.ts` — persisted Zustand state and live simulation data.
- `src/styles.css` — responsive design system, animations, dark theme, and component styling.

All data is local and simulated. Theme preference is persisted in LocalStorage.
