# FlowForm docs

Source for [docs.flowformhq.com](https://docs.flowformhq.com) (VitePress).

```bash
npm ci
npm run docs:dev     # local preview
npm run docs:build   # builds docs/.vitepress/dist and regenerates docs/public/llms-full.txt
```

- **Deploys:** every push to `main` builds the site and deploys it to staging (`staging-docs.flowformhq.com`). To publish to production, run the **Docs** workflow manually with `target: production`. PRs only build; they fail if `llms-full.txt` is stale.
- **Rollback:** run the **Docs** workflow with `target: production` and `ref` set to an older commit SHA.

The deploy job skips cleanly until the environment's secrets (`DOCS_DEPLOY_SSH_KEY`, `DOCS_DEPLOY_KNOWN_HOSTS`, `DOCS_DEPLOY_HOST`, `DOCS_DEPLOY_USER`) and variable (`DOCS_SITE_URL`) exist in the `staging` and `production` GitHub environments.
