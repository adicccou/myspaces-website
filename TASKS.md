# Open Tasks and Handoff

Last reviewed: 2026-12-02.

## Current

- [ ] Deploy website and `purchase-license` changes after resolving the production payment provider. The local Lifetime CTA points to Polar and the root buyer page sends `checkout_id` to `purchase-license`; on 2026-12-02, the Polar dashboard still said the organization was denied payment access, while the public website still linked to Lemon Squeezy. Confirm the provider can accept payments and the configured Supabase function is deployed before switching the live checkout.
- [ ] Deploy and configure the Polar license email flow from the MySpaces extension repository. Apply its delivery-audit migration, deploy the webhook, configure Polar `checkouts:read`/`license_keys:read` access, Resend API key and verified sender, and subscribe the Polar endpoint to `benefit_grant.created`.
- [ ] Verify the end-to-end sandbox purchase return, email, encrypted Supabase key record, extension license activation, and paid unlock in an isolated browser profile. Existing evidence confirms only that Polar granted a Sandbox test license; the buyer email was not received.
- [ ] Visually and end-to-end verify the purchase success view, paid-order check, issued license, and email in an isolated test flow. The static production build passed with `npm run build` on 2026-12-02; successful compilation does not verify provider or function configuration.

These items describe local-to-provider deployment and verification gaps. They do not imply that the website source has been deployed.

## Maintenance

- Record blockers with evidence, a status, and the next concrete action. Do not mark external integrations verified based on local source alone.
