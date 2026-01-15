# GUDID Chronicles: Netlify Deployment Guide

This guide will walk you through deploying the **GUDID Chronicles** application to **Netlify**. We will use **Vite** to scaffold the project, as it provides the best performance and compatibility for React 19 + TypeScript applications.

---

## Prerequisites

Before you begin, ensure you have the following installed/created:

1.  **Node.js** (Version 18 or higher): [Download Here](https://nodejs.org/)
2.  **Git**: [Download Here](https://git-scm.com/)
3.  **GitHub Account**: [Sign Up](https://github.com/)
4.  **Netlify Account**: [Sign Up](https://www.netlify.com/)
5.  **Code Editor**: (e.g., VS Code).

---

## Phase 1: Local Project Setup

First, we need to create a compilable project structure on your computer.

1.  **Open your Terminal** (Command Prompt, PowerShell, or Terminal).
2.  **Create a new Vite project**:
    Run the following command and follow the prompts.
    ```bash
    npm create vite@latest gudid-chronicles -- --template react-ts
    ```
3.  **Navigate into the folder**:
    ```bash
    cd gudid-chronicles
    ```
4.  **Install dependencies**:
    We need to install the libraries used in the code (Recharts, D3, Google GenAI).
    ```bash
    npm install
    npm install recharts d3 @google/genai @types/d3
    ```

---

## Phase 2: Integrating the Code

Now we will move the code files provided in the app into this new project structure.

### 1. File Structure Setup
Inside your project folder `gudid-chronicles/src`, delete the default files (`App.css`, `index.css`, `assets`). Create the following folder structure:

```text
src/
├── components/
├── services/
├── App.tsx
├── constants.ts
├── index.tsx (rename main.tsx to this, or paste content here)
├── types.ts
└── vite-env.d.ts
```

### 2. Copy File Contents
Copy the content from the provided files into the corresponding files in your `src` folder:

*   **`src/types.ts`**: Paste content from `types.ts`.
*   **`src/constants.ts`**: Paste content from `constants.ts`.
*   **`src/services/geminiService.ts`**: Create this file/folder and paste content.
*   **`src/components/DistributionCharts.tsx`**: Create this file/folder and paste content.
*   **`src/components/SupplyChainGraph.tsx`**: Create this file/folder and paste content.
*   **`src/components/AgentExecutor.tsx`**: Create this file/folder and paste content.
*   **`src/App.tsx`**: Paste content from `App.tsx`.

### 3. Update Entry Point
Vite usually creates a file named `src/main.tsx`.
*   Rename `src/main.tsx` to `src/index.tsx`.
*   Paste the content of the provided `index.tsx` into it.

### 4. Update `index.html`
In the **root** folder of your project (not `src`), find `index.html`. Replace its content with the following. This includes the Tailwind CSS CDN script required for styling:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>GUDID Chronicles - Supply Chain Analytics</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/index.tsx"></script>
  </body>
</html>
```

---

## Phase 3: Configuration (Crucial Step)

The application code uses `process.env.API_KEY` to access the Gemini API key. However, Vite applications run in the browser where `process.env` does not exist by default. We need to configure Vite to handle this.

1.  Open `vite.config.ts` in the project root.
2.  Replace its content with this configuration:

```typescript
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'

// https://vitejs.dev/config/
export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '');
  return {
    plugins: [react()],
    define: {
      'process.env.API_KEY': JSON.stringify(env.API_KEY)
    }
  }
})
```

This tells the build tool: *"When you see `process.env.API_KEY` in the code, replace it with the actual value from the environment variables."*

---

## Phase 4: Push to GitHub

1.  **Initialize Git**:
    ```bash
    git init
    git add .
    git commit -m "Initial GUDID Chronicles commit"
    ```
2.  **Create a Repository on GitHub**:
    *   Go to GitHub.com -> New Repository.
    *   Name it `gudid-chronicles`.
    *   **Do not** initialize with README or .gitignore (you already have them).
3.  **Push code**:
    *   Copy the commands shown by GitHub (under "…or push an existing repository from the command line").
    *   Example:
        ```bash
        git remote add origin https://github.com/YOUR_USERNAME/gudid-chronicles.git
        git branch -M main
        git push -u origin main
        ```

---

## Phase 5: Deploy on Netlify

1.  Log in to your **Netlify** account.
2.  Click **"Add new site"** -> **"Import an existing project"**.
3.  Select **GitHub**.
4.  Authorize Netlify and choose the `gudid-chronicles` repository you just pushed.
5.  **Build Settings**:
    *   Netlify should auto-detect React/Vite.
    *   **Build command**: `npm run build`
    *   **Publish directory**: `dist`
6.  **Environment Variables**:
    *   Click **"Add environment variables"**.
    *   **Key**: `API_KEY`
    *   **Value**: Your actual Google Gemini API Key. (Get one from [Google AI Studio](https://aistudio.google.com/) if you haven't).
7.  Click **"Deploy gcod-chronicles"**.

---

## Phase 6: Verification

Netlify will take about a minute to build your site. Once finished, you will get a URL (e.g., `https://gudid-chronicles-xyz.netlify.app`).

1.  Open the link.
2.  You should see the Dashboard.
3.  Go to **Agent Headquarters**.
4.  Test an agent (e.g., "Summary Analyst") to ensure the API Key is working correctly.

### Troubleshooting
*   **"API Key not found"**: Ensure you added the `API_KEY` in Netlify Site Configuration -> Environment Variables, and that you triggered a **redeploy** after adding it (Trigger Deploy -> Clear cache and deploy site).
*   **Blank Screen**: Open browser console (F12). If you see errors about `process is not defined`, ensure you updated `vite.config.ts` exactly as shown in Phase 3.
