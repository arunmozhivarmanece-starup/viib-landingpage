# VIIV website architecture

VIIV is a Next.js App Router application deployed to the `viib-india` Vercel project in the `varman-innovation-labs` team. The canonical production site is [www.viivindia.com](https://www.viivindia.com).

## High-level design

```mermaid
flowchart LR
    Source["GitHub · Next.js source and content"] --> Release["Vercel CLI · staged build and promotion"]
    Release --> Runtime["Vercel · viib-india"]
    Visitor["Site visitor"] --> Runtime
    Runtime --> Pages["Degree and Full-Stack Business pages"]
    Runtime --> Lead["/api/lead"]
    Runtime --> OTP["/api/lead-otp"]
    Lead --> CRM["Zoho CRM"]
    OTP --> Webhook["n8n · OTP delivery"]
```

## Pages and content

| URL | Purpose | Source |
| --- | --- | --- |
| `/` and `/degree` | Degree homepage | `src/app/(site)/degree/page.tsx` and components in `src/components/viiv` |
| `/degree/*` | UG program, admissions, campus life, library and related pages | `src/app/(site)/degree` and content in `src/content` |
| `/full-stack-business` | Full-Stack Business program landing page | `src/app/(landing)/full-stack-business/page.tsx` and `src/content/landing` |

Public copy is maintained in TypeScript content modules and some page components. For example, the founder bio appears in the degree homepage's `EnvisionedBySection`, the How to Apply content, and `src/content/landing/founder.ts`. Updating this copy currently requires a code change and a new build.

The site's lead endpoint sends submissions to Zoho CRM. The OTP endpoint calls n8n to deliver codes and handles verification server-side. Those flows are separate from the public page copy.

## Release and recovery

Code changes are reviewed in GitHub. The current release workflow builds a Vercel candidate with production configuration while leaving the live domains on the previous deployment. Smoke-test the protected candidate, record the current production deployment ID, and then promote the candidate to `viib-india`. Verify the main routes on the canonical domain. If the release breaks a critical flow, use Vercel Instant Rollback to restore the recorded deployment.

## Proposed editable content

Start with a private Google Sheet for shared public copy, such as founder details and experience. Give authorized editors access to the sheet. Have a server-side reader validate published rows, cache the last valid content, and fall back to the current source defaults. Define a publishing step so draft edits can be reviewed before they appear on the site. Keep lead submissions, OTP data, and credentials in their existing systems.
