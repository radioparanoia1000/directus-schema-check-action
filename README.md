# Directus Schema Check Action

A GitHub Action that validates your Directus schema against snapshot files. This ensures that database schema changes are always tracked and committed to version control.

## Features

- ✅ Validates current schema matches latest snapshot
- ✅ Automatically starts Directus if needed
- ✅ Provides detailed diff output when changes detected
- ✅ Configurable timeout and failure behavior
- ✅ Works with any Directus setup (Docker Compose)
- ✅ Supports PostgreSQL, MySQL, SQLite, and other databases

## Usage

### Basic Example

```yaml
name: Schema Check

on:
  pull_request:
    branches: [main]

jobs:
  validate-schema:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - run: npm ci
      
      - name: Check Directus schema
        uses: radioparanoia1000/directus-schema-check-action@v1
        with:
          directus-key: ${{ secrets.DIRECTUS_KEY }}
          directus-secret: ${{ secrets.DIRECTUS_SECRET }}
```

### Isolated Job (Like Reusable Workflow)

```yaml
jobs:
  schema-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - uses: radioparanoia1000/directus-schema-check-action@v1
        with:
          directus-key: ${{ secrets.DIRECTUS_KEY }}
          directus-secret: ${{ secrets.DIRECTUS_SECRET }}
  
  deploy:
    needs: schema-check
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."
```

### Custom Configuration

```yaml
- uses: radioparanoia1000/directus-schema-check-action@v1
  with:
    directus-key: ${{ secrets.DIRECTUS_KEY }}
    directus-secret: ${{ secrets.DIRECTUS_SECRET }}
    directus-url: 'http://localhost:8055'
    compose-file: 'docker/directus/docker-compose.yml'
    snapshots-dir: 'database/snapshots'
    startup-timeout: '90'
    fail-on-diff: 'true'
```

### Using Outputs

```yaml
- name: Check schema
  id: schema-check
  uses: radioparanoia1000/directus-schema-check-action@v1
  with:
    directus-key: ${{ secrets.DIRECTUS_KEY }}
    directus-secret: ${{ secrets.DIRECTUS_SECRET }}
    fail-on-diff: 'false'

- name: Handle schema differences
  if: steps.schema-check.outputs.has-diff == 'true'
  run: |
    echo "Schema has changed!"
    echo "Status: ${{ steps.schema-check.outputs.status }}"
    echo "Diff: ${{ steps.schema-check.outputs.diff-output }}"
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `directus-key` | Directus KEY secret | Yes | - |
| `directus-secret` | Directus SECRET secret | Yes | - |
| `directus-url` | Directus instance URL | No | `http://localhost:8055` |
| `compose-file` | Path to docker-compose.yml | No | `directus/docker-compose.yml` |
| `snapshots-dir` | Snapshots directory path | No | `snapshots` |
| `startup-timeout` | Seconds to wait for Directus startup | No | `60` |
| `fail-on-diff` | Fail if schema differences found | No | `true` |
| `db-client` | Database client type | No | `postgres` |
| `db-host` | Database host | No | `postgres` |
| `db-port` | Database port | No | `5432` |
| `db-database` | Database name | No | `directus` |
| `db-user` | Database user | No | `directus` |
| `db-password` | Database password | No | `directus` |

## Outputs

| Output | Description |
|--------|-------------|
| `status` | Validation status: `current`, `outdated`, `error`, or `no-snapshots` |
| `has-diff` | Whether differences were found (`true`/`false`) |
| `diff-output` | The schema diff output (if differences found) |
| `snapshot-file` | Path to the latest snapshot file used |

## Secrets Setup

Add these secrets to your repository (Settings → Secrets and variables → Actions):

```bash
# Generate random keys
DIRECTUS_KEY=$(openssl rand -base64 32)
DIRECTUS_SECRET=$(openssl rand -base64 32)
```

Add as repository secrets:
- `DIRECTUS_KEY`
- `DIRECTUS_SECRET`

## How It Works

1. **Checks for snapshots** - Looks for `.yaml` files in the snapshots directory
2. **Starts Directus** - Launches your Docker Compose setup if needed
3. **Runs schema diff** - Compares current schema against latest snapshot
4. **Reports results** - Fails the action if differences found (configurable)

## Local Development Workflow

This action works best when paired with local pre-commit hooks that auto-generate snapshots:

```bash
# .husky/pre-commit
npx directus schema snapshot ./snapshots/snapshot-$(date +%Y%m%d-%H%M%S).yaml
git add snapshots/
```

## Troubleshooting

### "Directus failed to start"
- Check your `docker-compose.yml` configuration
- Increase `startup-timeout` if needed
- Verify database credentials

### "No snapshots found"
- Create initial snapshot: `npx directus schema snapshot ./snapshots/initial.yaml`
- Ensure snapshots directory exists and contains `.yaml` files

### "Schema diff command failed"
- Verify Directus is accessible at the specified URL
- Check database connection settings
- Review Docker Compose logs

## Next Steps

- Add workflow status badge to README
- Publish to GitHub Marketplace (optional)
- Add tests using `.github/workflows/test.yml`
- Create additional examples for different use cases

## Contributing

Contributions welcome! Please open an issue or pull request.

## License

MIT License - see LICENSE file for details