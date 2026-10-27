# cosmic-arcana-storefront

Cosmic Arcana frontend + BFF (Next.js): an AI fortune-teller that turns your question, tarot cards and real NASA data into a fictional reading. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending

## Where it sits

Read from the compose files that start the application for validation.

```mermaid
flowchart LR
  cosmic_arcana_storefront[cosmic-arcana-storefront]
  history_service_api[history-service-api]
  mcp_service_api[mcp-service-api]
  tarot_service_api[tarot-service-api]
  cosmic_arcana_storefront -->|HTTP| history_service_api
  cosmic_arcana_storefront -->|HTTP| mcp_service_api
  cosmic_arcana_storefront -->|HTTP| tarot_service_api
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

### Calls

- [history-service-api](https://github.com/Cosmic-Arcana/history-service-api/wiki) over HTTP
- [mcp-service-api](https://github.com/Cosmic-Arcana/mcp-service-api/wiki) over HTTP
- [tarot-service-api](https://github.com/Cosmic-Arcana/tarot-service-api/wiki) over HTTP

## Contracts

- Depends on [cosmic-arcana-sdk](https://github.com/Cosmic-Arcana/cosmic-arcana-sdk/wiki), asking for `^0.1.0` (runtime)

## Security and dependencies

Open Dependabot alerts: 3 critical, 5 high, 8 medium, 1 low.
Packages in GitHub's dependency graph: 435.

- [Security policy](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/security/policy)
- [Dependabot alerts](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/security/dependabot)
- [Dependency graph](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/network/dependencies)

Generated from the repositories by `npm run wiki` in [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki); edits made here are overwritten.
