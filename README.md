# hugin.thore.me

The public site for **Hugin**, the iPhone reminder app (repo and bundle id: My Notifies,
`me.thore.mynotifies`) — landing page, privacy policy, support page and terms. Danish first,
English below on every page.

Served by **GitHub Pages from the `main` branch** of the public repo `hugin-website`. There is
no build step and no GitHub Action: plain HTML, published as-is. A push to `main` is live in
about 30 seconds.

| Path | File |
|---|---|
| `/` | `index.html` |
| `/privacy/` | `privacy/index.html` |
| `/support/` | `support/index.html` |
| `/tos/` | `tos/index.html` — terms of use, doubling as the EULA |
| `/terms/`, `/eula/` | redirects to `/tos/`, so a guessed URL still lands |

`CNAME` holds the custom domain. Do not delete it — Pages resets the domain without it.

## DNS

`hugin.thore.me` uses **four A records**, not a CNAME — Clerk's production records (five
CNAMEs, as for Kurven: `clerk.hugin.thore.me`, `accounts.…`, `clkmail.…` and two DKIM entries,
copied from the Clerk dashboard) live *below* this name, and a CNAME at a node above them is
provider-dependent behaviour. A records place no such restriction.

```
hugin  A  185.199.108.153
hugin  A  185.199.109.153
hugin  A  185.199.110.153
hugin  A  185.199.111.153
```

> **Never add an SPF record to `hugin.thore.me`.** This is the domain Clerk sends sign-in
> codes from, authenticated by its DKIM records. An SPF record that does not list Clerk tells
> receiving servers Clerk may not send as this name, and sign-in emails start landing in spam
> days later with nothing pointing back at the DNS edit.

## Mail

The public contact address is **`hugin@thore.me`**, an alias on `thore.me` at one.com. It
lives on the parent domain because one.com cannot host mail for the subdomain.

## Where these URLs are used

| URL | Used by |
|---|---|
| `/privacy` | App Store Connect (required) · Google OAuth consent screen · "Om Hugin" in the app's Settings |
| `/tos` | Google OAuth consent screen · "Om Hugin" |
| `/support` | App Store Connect (required) · "Om Hugin" |
| `/` | Google OAuth consent screen — "Application home page" |
