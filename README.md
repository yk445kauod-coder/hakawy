# Hakawy

<p align="center"><img src="brand/banner.svg" alt="hakawy - Egyptian folktales, read aloud" width="100%"></p>

An Egyptian folktales reading app: browse story collections, read a full story, leave
comments, submit your own story and chat with an AI assistant about what you read.

**Stack:** React 19, Vite, TypeScript, Tailwind CSS, Firebase (Auth, Firestore, Storage),
Google Gemini via `@google/genai`, jsPDF for PDF export.

## Features

- Story library with cards, categories and a skeleton loading state
- Full story view with comments and an AI chat panel
- Story submission form
- PDF export of a story
- Responsive sidebar layout with a splash screen
- Ad placeholder component (unused by default)

## Run locally

```bash
npm install
npm run dev
```

The Firebase project config lives in `services/firebase.ts` and the Gemini call in
`api/gemini.ts`. Replace both with your own project before deploying a fork.

## Build

```bash
npm run build
npm run preview
```

## Status

Working web app. Deployed through Netlify (`netlify.toml`). No automated tests yet.

## License

MIT. See [LICENSE](LICENSE).
