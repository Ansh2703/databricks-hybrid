# Databricks Hybrid Workflow - CI/CD Demo

This project demonstrates a **Hybrid CI/CD workflow** for Databricks, combining the best aspects of GitFlow and Trunk-Based Development.

## 🎯 What is Hybrid Workflow?

Hybrid workflow balances **development speed** with **production safety**:
- **2 long-lived branches**: `dev` and `main`
- **2 environments**: DEV and PROD (no staging needed)
- **Short-lived feature branches** (1-7 days max)
- **Fast iteration** in dev, **controlled promotion** to production

## 🏗️ Architecture

### Branch Structure
```
main (production)
  ↑
  └── PR (requires approval) ───────────┐
      ↑                                 │
dev (development, auto-deploy)          │
  ↑                                     │
  └── PR (automated CI) ────────────────┘
      ↑
feature/* (short-lived)
```

### Medallion Architecture
This project implements a medallion (multi-hop) architecture:
- **Bronze**: Raw data ingestion from Databricks sample datasets
- **Silver**: Data cleansing, quality checks, standardization
- **Gold**: Business-level aggregations and analytics

## 📋 Workflow

### 1. Feature Development
```bash
# Create feature branch from dev
git checkout dev
git pull origin dev
git checkout -b feature/add-new-metric

# Make changes, test locally
# ...

# Push and create PR to dev
git push origin feature/add-new-metric
# Create PR: feature/add-new-metric → dev
```

### 2. Merge to DEV
- ✅ CI runs: formatting, linting, unit tests, bundle validation
- ✅ On merge → **Auto-deploys to DEV environment**
- 📊 Tables created in `hybrid.hybrid_dev`
- 🔗 Test in real Databricks environment

### 3. Promote to Production
```bash
# When dev is stable and ready for production
# Create PR: dev → main
```

- ✅ CI runs full test suite
- ⚠️ **Requires manual approval** (branch protection)
- ✅ On merge → **Auto-deploys to PROD environment**
- 📊 Tables created in `hybrid.hybrid_prod`
- 🏷️ Automatic release tagging

## 🚀 CI/CD Pipeline

### Pull Request Validation
Runs on every PR to `dev` or `main`:
- Code formatting check (black)
- Code linting (flake8)
- Unit tests (pytest)
- Integration tests (pytest)
- Bundle validation

### DEV Deployment
Triggers on push to `dev` branch:
1. Deploy bundle to Databricks DEV
2. Run medallion ETL job
3. Verify tables in `hybrid.hybrid_dev`

### PROD Deployment
Triggers on push to `main` branch:
1. Deploy bundle to Databricks PROD
2. Run medallion ETL job
3. Verify tables in `hybrid.hybrid_prod`
4. Tag release with version number

## 📂 Project Structure

```
databricks-hybrid/
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD pipeline definition
├── notebooks/
│   ├── bronze_ingestion.py     # Raw data ingestion
│   ├── silver_transformation.py # Data quality & cleansing
│   └── gold_aggregation.py     # Business aggregations
├── resources/
│   └── jobs/
│       └── medallion_job.yml   # Job definition (bronze→silver→gold)
├── tests/
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   └── conftest.py            # Pytest fixtures
├── databricks.yml             # Bundle configuration
└── README.md                  # This file
```

## 🔧 Setup

### Prerequisites
- Databricks workspace
- GitHub repository
- Unity Catalog with `hybrid` catalog created

### GitHub Secrets
Add to your GitHub repository settings:
- `DATABRICKS_TOKEN`: Personal access token or service principal token

### Branch Protection
Configure branch protection for `main`:
1. Go to Settings → Branches → Add rule
2. Branch name pattern: `main`
3. ✅ Require pull request reviews before merging
4. ✅ Require status checks to pass (select "Validate & Test")
5. Save changes

## 🎓 Key Principles

### Short-Lived Feature Branches
- Keep feature branches alive < 7 days
- Small, incremental changes
- Merge to dev frequently

### DEV as Integration Environment
- `dev` branch auto-deploys → test in real Databricks
- Catches integration issues early
- Fast feedback loop

### Protected Production
- `main` branch requires manual approval
- Deploy only when dev is stable
- Automatic release tagging for rollback

### High Test Coverage
- Unit tests run on every PR
- Integration tests validate data pipelines
- Bundle validation catches config errors

## 📊 Environments

| Environment | Branch | Catalog | Schema | Auto-Deploy |
|------------|--------|---------|--------|-------------|
| DEV | `dev` | `hybrid` | `hybrid_dev` | ✅ Yes |
| PROD | `main` | `hybrid` | `hybrid_prod` | ✅ Yes (after approval) |

## 🆚 Hybrid vs Other Workflows

### vs GitFlow
- ✅ **Simpler**: 2 branches instead of 3+
- ✅ **Faster**: No staging environment
- ✅ **Less overhead**: Fewer merges required

### vs Trunk-Based
- ✅ **Safer**: Dev buffer before production
- ✅ **Better for learning**: Test in dev first
- ✅ **Approval gates**: Manual review before prod

## 🔄 Common Operations

### Start New Feature
```bash
git checkout dev
git pull origin dev
git checkout -b feature/my-feature
```

### Update from Dev
```bash
git checkout feature/my-feature
git pull origin dev
```

### Deploy to Production
```bash
# Create PR: dev → main
# Get approval
# Merge → Auto-deploys
```

### Rollback Production
```bash
# Find previous working tag
git tag -l "v1.0.*"

# Checkout and force push
git checkout v1.0.42
git push origin main --force
```

## 📞 Support

For issues or questions:
- Create GitHub issue
- Contact: mybeats320@gmail.com

## 📚 Resources

- [Databricks Asset Bundles](https://docs.databricks.com/dev-tools/bundles/)
- [Medallion Architecture](https://www.databricks.com/glossary/medallion-architecture)
- [Hybrid Workflow Best Practices](https://trunkbaseddevelopment.com/)

---

**Happy Deploying! 🚀**
