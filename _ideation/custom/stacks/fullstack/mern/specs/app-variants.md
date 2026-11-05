# App Variants

## Branch Naming Conventions

creating versions of the main app (master or main branch)

- **app variants**
  - `variant-`, `variant/`
  - Parallel implementations with different tech stacks
- **possible migrations**
  - `migration-`, `migration-`
  - Upgrade paths or architectural shifts meant to eventually merge into `main`
- **testing/experimenting**
  - `sandbox-`, `sandbox-`
  - Temporary branches for testing new ideas or older implementations
- templating
  - `template-`, `template-`
  - Clean starter baselines meant for cloning new projects

```sh
# samples

# default:
# master or main: js, nosql version

# variants:
# variant/ts : ts version
# variant/sql : sql version
# variant/sql-ts : ts, sql version

# migrations:
# migration/sql : sql version
# migration/nosql : nosql version

# sandbox:
# template/ts : ts version
# template/sql : sql version
# template/sql-ts : ts, sql version

# templates:
# template/ts : ts version
# template/sql : sql version
# template/sql-ts : ts, sql version

```
