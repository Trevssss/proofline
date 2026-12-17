# Proofline

Proofline is a portfolio writing and review app. This folder contains the source copied from the live AppDeploy version.

## Run the frontend locally

1. Install Node.js.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local address shown.

## Hosting elsewhere

The frontend uses Vite and React. The backend files in `backend/` use AppDeploy's `@appdeploy/sdk` runtime, so deploying this folder directly to Vercel or Netlify will not automatically migrate the AI endpoints. Those endpoints need to be adapted to the new host's serverless functions and AI provider setup.

The app's current public URL is https://proofline-gqpy33.v2.appdeploy.ai/.