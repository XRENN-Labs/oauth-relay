# XRENN™ EdgeGuardian - OAuth relay

A single static page that lets XRENN™ EdgeGuardian NIS2 appliances connect a
Gmail account for alert delivery, even though each appliance lives on its
customer's own local network with no public address of its own.

## Why this exists

Google requires an OAuth redirect URI to resolve on a domain it recognizes
as public (`.local` / mDNS addresses are rejected outright). EdgeGuardian
appliances are deliberately LAN-only, so Google is told to redirect here
instead, on a domain XRENN™ owns. This page's only job is to bounce the
browser straight back to the appliance that started the connection,
carrying the same authorization code Google issued.

## What it does, precisely

`google/callback.html` reads the `code`/`error` query parameters Google
appends and immediately redirects the browser to
`https://edgeguardian.local/api/v1/settings/alerts/oauth/google/callback`
with the same query string attached. That hardcoded target never changes
and is never read from user input.

## What it does not do

- It does not run any server-side logic. No backend, no database, no logs
  beyond standard static-hosting access logs.
- It never sees, stores, or transmits a client secret, an access token, or
  a refresh token.
- It loads no third-party scripts, fonts, or stylesheets, so nothing else
  ever observes the authorization code in transit.
- It only ever redirects to the one address above. It cannot be used to
  redirect anywhere else.

The authorization code itself is single-use and short-lived, and the
appliance that receives it independently verifies a per-admin, single-use
state token before accepting it.

## License

See [LICENSE](LICENSE).
