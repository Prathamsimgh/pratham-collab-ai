# Contributing

Thanks for your interest in Pratham Collab AI. Small, focused changes
are easiest to review.

## Before you start

- Install dependencies in the app directory (`pratham-collab-ai/`) with
  `npm install`.
- Copy the example environment file if one is present and add your own
  AI provider keys locally. Never commit real API keys.
- Run the dev server with `npm run dev` and check your change in the
  browser before opening a pull request.

## Making a change

1. Create a branch with a short, descriptive name, e.g.
   `fix/editor-cursor-sync` or `docs/setup-guide`.
2. Keep each pull request to one topic: a fix, a feature, or docs.
3. Match the existing code style (TypeScript, functional React
   components, Tailwind utility classes).
4. Run `npm run build` locally so type and build errors surface before
   review, not in deployment.

## Pull requests

- Describe what changed and why, and link any related issue.
- Include a screenshot or short recording for visible UI changes.
- Note any new environment variables the change needs, without pasting
  secret values.

## Reporting bugs

Open an issue with the steps to reproduce, what you expected, what
happened instead, and your browser and OS versions. If the bug involves
collaboration sync, mention how many users were editing at the time.
