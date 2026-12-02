# Admin Dashboard block

Adds the shared DeesseJS Admin dashboard to an existing Next.js application. The block creates the optional catch-all route at `/admin` and uses the host application's existing Deesse runtime and `/login` sign-in route.

Installation also registers the Admin plugin in the host's existing `packages/deessejs/src/runtime.ts` and adds `deesse/plugins/admin/styles.css` to the existing web global stylesheet. These changes are declared as structured CLI integrations so they can be previewed, applied additively, and checked for conflicts.

The dashboard UI and renderer come from `deesse`; this block does not copy a replacement runtime, stylesheet, package manifest, generated schema, or migration. It does not create an output package or a consumer folder named after this block. Feature blocks can later contribute Admin pages through the Admin plugin's page registry.

## Route

The generated route uses `AdminPage` from `deesse/plugins/admin/next`, passes the host `deesse` runtime, supports nested Admin paths, and redirects unauthenticated visitors to `/login`.

## Requirements

- An existing DeesseJS Next.js application with `apps/web` and `packages/deessejs` targets.
- The `deesse` package version must export `deesse/plugins/admin/next` and `deesse/plugins/admin/styles.css`.
- The host remains responsible for Admin schema generation and reviewed migrations if required by its installed Admin plugin version.
