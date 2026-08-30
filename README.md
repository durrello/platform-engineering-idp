# platform-engineering-idp

A reference for an **Internal Developer Platform (IDP)** — the self-service layer that lets product
teams ship without filing tickets. It includes Backstage-style **service catalog** entities,
**golden-path** scaffolder templates, and the paved-road defaults a platform team provides.

Platform engineering is the discipline of building the "paved road": opinionated, self-service
tooling that makes the right way the easy way.

## What's here

```
.
├── catalog/
│   ├── catalog-info.yaml        # Backstage Component/System/API entities
│   └── org.yaml                 # Teams + ownership
├── templates/
│   └── service-template/        # Golden-path scaffolder template
│       ├── template.yaml        # Backstage Software Template
│       └── skeleton/            # What gets generated for a new service
│           ├── catalog-info.yaml
│           ├── Dockerfile
│           └── .github/workflows/ci.yml
└── docs/
    └── paved-road.md            # The platform's opinionated defaults
```

## What this demonstrates

- Platform-engineering thinking: self-service over tickets, golden paths over snowflakes
- Backstage software catalog modeling (Components, Systems, APIs, ownership)
- Scaffolder templates that generate a fully-wired service (Dockerfile + CI + catalog entry)
- Treating internal developer experience as a product

## How a developer uses it

1. Open the platform portal (Backstage) and pick **"Create a new service."**
2. Fill in name + owner. The scaffolder generates a repo from
   [`templates/service-template`](templates/service-template) — already containerised, with CI, and
   registered in the catalog.
3. The service appears in the catalog with its owner, docs, and dependencies linked.

## The paved road (defaults provided)

| Concern | Paved-road default |
|---------|-------------------|
| Build/Deploy | Reusable CI (see [cicd-pipeline-templates](https://github.com/durrello/cicd-pipeline-templates)) |
| Runtime | Kubernetes via [gitops-kubernetes-platform](https://github.com/durrello/gitops-kubernetes-platform) |
| Observability | Auto-wired ([kubernetes-monitoring-helm-chart](https://github.com/durrello/kubernetes-monitoring-helm-chart)) |
| Secrets | [Vault](https://github.com/durrello/vault-on-kubernetes) |
| Security | [devsecops-starter-kit](https://github.com/durrello/devsecops-starter-kit) scans in CI |

This IDP ties the other platform repos together into a single self-service developer experience.

## License

MIT


---

<div align="center">

### Built by

**Durrell Gemuh** - Founder @ NextGen Playground | DevOps & Cloud Infrastructure Engineer | AWS Community Builder

[![Portfolio](https://img.shields.io/badge/Portfolio-durrellgemuh.com-000?style=flat-square&logo=vercel)](https://durrellgemuh.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-durrello-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/durrello/)
[![Dev.to](https://img.shields.io/badge/Dev.to-durrello-0A0A0A?style=flat-square&logo=devdotto)](https://dev.to/durrello)
[![X](https://img.shields.io/badge/X-@durrelloo-000?style=flat-square&logo=x)](https://x.com/durrelloo)
[![GitHub](https://img.shields.io/badge/GitHub-durrello-181717?style=flat-square&logo=github)](https://github.com/durrello)
[![Email](https://img.shields.io/badge/Email-durrell.gemuh.a@gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:durrell.gemuh.a@gmail.com)

---

⭐ **Star this repo** if you found it useful - it helps others discover it!

</div>
