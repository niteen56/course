# Full-Stack SaaS: 20 GitHub Repositories

A curated collection for building SaaS applications with React, Next.js, and TypeScript. This list distinguishes runnable starters and complete applications from libraries that you integrate into your own app.

## Start with this stack
- Next.js + React + TypeScript
- Tailwind CSS + shadcn/ui
- PostgreSQL with Drizzle ORM, or Supabase-managed PostgreSQL
- Better Auth for authentication (or Supabase Auth; choose one)
- Stripe or Paddle for billing (choose one)
- React Email for email templates
- Inngest or Trigger.dev for background jobs (choose one)
- Playwright for browser testing

## 1. Starter projects

1. **[Create T3 App](https://github.com/t3-oss/create-t3-app)** — TypeScript-first Next.js starter; select integrations for your app. Start with `pnpm create t3-app@latest`.
2. **[Ixartz SaaS Boilerplate](https://github.com/ixartz/SaaS-Boilerplate)** — SaaS-oriented Next.js starter with common foundations. Clone it and follow its README for environment variables and startup.
3. **[BoxyHQ SaaS Starter Kit](https://github.com/boxyhq/saas-starter-kit)** — B2B/enterprise SaaS foundations, especially tenant and enterprise identity concepts. Clone and follow its service setup guide.
4. **[Blazity Next SaaS Starter](https://github.com/Blazity/next-saas-starter)** — existing Next.js SaaS starter/reference. Verify its current compatibility and maintenance before adopting.
5. **[Paddle Next.js Starter Kit](https://github.com/PaddleHQ/paddle-nextjs-starter-kit)** — Next.js example for Paddle billing. Configure sandbox credentials and webhooks before testing checkout.

## 2. Complete applications to study and adapt

6. **[Cal.com](https://github.com/calcom/cal.com)** — scheduling SaaS: booking, availability, teams and calendar integrations. Large monorepo; follow its development guide.
7. **[Dub](https://github.com/dubinc/dub)** — link-management SaaS with short links, domains, analytics and workspaces.
8. **[Twenty CRM](https://github.com/twentyhq/twenty)** — modern CRM with contacts, companies, pipelines and business workflows.
9. **[Payload CMS](https://github.com/payloadcms/payload)** — TypeScript headless CMS and admin application; bootstrap with `npx create-payload-app@latest`.
10. **[Vercel Commerce](https://github.com/vercel/commerce)** — commerce storefront architecture and provider integrations; verify the current provider and branch.

## 3. Backend, authentication and database

11. **[Supabase](https://github.com/supabase/supabase)** — PostgreSQL platform with auth, storage, realtime and local tooling. Client packages: `pnpm add @supabase/supabase-js @supabase/ssr`.
12. **[Better Auth](https://github.com/better-auth/better-auth)** — TypeScript authentication, sessions, social providers and plugins. Install: `pnpm add better-auth`.
13. **[Drizzle ORM](https://github.com/drizzle-team/drizzle-orm)** — TypeScript ORM and SQL migrations. Install: `pnpm add drizzle-orm` and `pnpm add -D drizzle-kit`.
14. **[tRPC](https://github.com/trpc/trpc)** — type-safe APIs between TypeScript clients and servers. Install packages based on the current integration guide.
15. **[Appwrite](https://github.com/appwrite/appwrite)** — alternative backend platform for authentication, databases, storage and functions.

## 4. UI, billing, email and background jobs

16. **[shadcn/ui](https://github.com/shadcn-ui/ui)** — customizable React components for dashboards, forms, dialogs and tables. Start with `pnpm dlx shadcn@latest init`.
17. **[Stripe Node SDK](https://github.com/stripe/stripe-node)** — Stripe API client for checkout, subscriptions, invoices and webhooks. Install: `pnpm add stripe`.
18. **[React Email](https://github.com/resend/react-email)** — build transactional email templates with React. Install: `pnpm add @react-email/components`.
19. **[Inngest](https://github.com/inngest/inngest)** — durable background jobs and event-driven workflows; use its TypeScript/Next.js SDK guide.
20. **[Trigger.dev](https://github.com/triggerdotdev/trigger.dev)** — long-running background tasks and workflows for TypeScript apps; use its current Next.js setup guide.

## Clone, install, configure and run

### Clone
```bash
git clone https://github.com/t3-oss/create-t3-app.git
cd create-t3-app
```
Replace the URL and directory with the repository you choose. For a generated T3 project, use the CLI command shown above instead of cloning the template repository.

### Install
```bash
pnpm install
```
Use the package manager indicated by the repository's lockfile and README (some projects use npm, Yarn or Bun).

### Configure environment variables
Look for `.env.example` or `.env.local.example`, copy it if the project provides one, then fill in the required values:
```bash
cp .env.example .env
```
Typical settings may include `DATABASE_URL`, an authentication secret, the public application URL, payment API keys and webhook secrets. Names vary by project. Never commit real credentials.

### Set up services and database
Start required local services using the project's Docker Compose or platform instructions. Run the database migration command specified by that project. Do not assume every project uses Drizzle or the same database.

### Run locally
```bash
pnpm dev
```
Open `http://localhost:3000` if that is the URL printed by the dev server. Commands, ports and prerequisites vary by repository.

### Customize
Common locations (not universal): `app/` or `src/app/` for routes; `components/` for UI; `lib/` for shared helpers; `server/` for server code; `db/` for schema and queries; `public/` for static assets. Inspect the actual project structure before editing.

## Suggested build order
1. Choose one starter: Create T3 App or one SaaS boilerplate. Do not combine multiple starters.
2. Choose one database approach: Supabase-managed PostgreSQL or PostgreSQL with Drizzle.
3. Choose one authentication provider and enforce authorization server-side.
4. Add shadcn/ui components and build the dashboard.
5. Add Stripe or Paddle in test/sandbox mode; verify signed webhooks server-side and make handlers idempotent.
6. Add transactional email templates and a delivery provider.
7. Add Inngest or Trigger.dev only when background workflows are needed.
8. Add tests, rate limiting, logging, backups, monitoring and deployment configuration.

## Production checklist
- Read the license and verify commercial-use terms for every dependency and starter.
- Review recent releases, commit history, security advisories and dependency health.
- Check supported Node.js, React, Next.js and database versions.
- Keep secrets in environment variables or a secrets manager, never in Git.
- Enforce tenant isolation and role-based access in server-side code and database policies.
- Verify payment webhook signatures; never trust client-side payment status.
- Plan migrations, backups, observability, error handling and automated tests.
- A demo or starter template is not automatically production-ready.

**Maintenance note:** GitHub projects and setup commands change. Treat this as a curated index; always follow the current repository README and official docs before installing or deploying.