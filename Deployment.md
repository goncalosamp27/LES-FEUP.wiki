# Deployment & CI/CD

## Branching Strategy

| Branch | Environment | Purpose |
|---------|--------------|----------|
| `main` | **Staging** | Used for integration and internal testing. Each push or merged PR triggers automatic deployment to the staging environment. |
| `production` | **Production** | Contains stable, production-ready code. Tagged versions (`v*`) trigger a production deployment and create a GitHub Release. |

---

## Deployment Links

| Environment | URL                                                |
|-------------|----------------------------------------------------|
| **Staging** |  https://matchby-d4eweaajaffthmh6.italynorth-01.azurewebsites.net   |
| **Production** | https://matchby.me/        |

---

## CI/CD Flow

### Staging (main branch)

Every push or merge into `main` runs:

- Build & test (CI)  
- Deployment to the **Azure App Service – Staging slot**

### Production (production branch)

The `production` branch is always stable.

When a **version tag** (e.g., `v1.2.0`) is created on `production`:

- CI builds and tests the code again  
- CD deploys it to **Azure App Service – Production slot**
- A **GitHub Release** is automatically generated with release notes and the build artifact

---

## Technology Stack

| Component | Technology |
|-----------|-----------|
| **CI/CD Platform** | GitHub Actions |
| **Hosting** | Azure App Service |
| **Database** | PostgreSQL (Supabase) |
| **File Storage** | AWS S3 (via Supabase Storage) |

---

## Related Documentation

- [Home](Home.md) - Main documentation index
- [Architecture](Architecture.md) - System architecture
- [Sprint Reviews](Iteration-1.md) - Deployment history

