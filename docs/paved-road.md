# The Paved Road

The paved road is the set of opinionated, supported defaults the platform team provides. Teams can
leave it — but on it, everything just works. The goal: make the right way the easy way.

## Principles

1. **Self-service over tickets.** Developers provision what they need through the portal, not by
   waiting on the platform team.
2. **Golden paths, not golden cages.** Opinionated defaults that are easy to adopt, possible to
   override.
3. **Paved road is a product.** The platform team treats internal developers as customers, with a
   roadmap, docs, and support.
4. **Cognitive load is the enemy.** Hide accidental complexity (networking, TLS, CI plumbing) so
   teams focus on their domain.

## What you get for free on the road

| Capability | How it's provided |
|------------|-------------------|
| New service in minutes | Backstage scaffolder golden-path template |
| Build, test, scan, sign | Reusable CI workflows |
| Deploy to Kubernetes | GitOps (ArgoCD) — commit to ship |
| Observability | ServiceMonitor + alerts auto-included in the chart |
| Secrets | Vault with Kubernetes auth |
| Security scanning | DevSecOps pipeline gates every PR |
| Service ownership + docs | Backstage catalog |

## When to leave the road

You can. But you then own the parts you replaced — CI, deploys, monitoring, secrets, on-call
tooling. Most teams find the road covers 90% of what they need.

## Measuring the platform

- **Time to first deploy** for a new service (target: < 1 day)
- **Adoption**: % of services on the paved road
- **Developer satisfaction** (periodic survey)
- **Change failure rate** and **lead time** (DORA metrics)
