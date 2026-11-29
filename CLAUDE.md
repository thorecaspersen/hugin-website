# hugin-website — rules for agents

The public site for Hugin (the app's repo is `~/code/My-Notifies`). Plain HTML and one
stylesheet, served by GitHub Pages from `main`. See `README.md` for the paths and the DNS.

## What the site may say

1. **Every claim must be true of the app that ships.** Check it against `~/code/My-Notifies`
   before writing it: `CLAUDE.md`, `docs/features/spec.md` (D-numbers), `docs/features/features.md`,
   the strings in `ios/App/MyNotifies/Shared/UIStrings.swift` and `Localizable.xcstrings`, and the
   code when those disagree. A path in the app is written with the app's own words, in both
   languages (`Indstillinger → Konto og sikkerhedskopi → Slet konto` /
   `Settings → Account and backup → Delete account`).
2. **The privacy page's data table names exactly what the app's privacy manifests name**
   (`PrivacyInfo.xcprivacy` in the app and its three extensions) and what App Store Connect's
   privacy answers say. Change one, change all three.
3. **Never write "nothing leaves your phone"** or anything like it. Signed out, the app sends
   nothing to One API, but Apple's map tiles and the sign-in service still see traffic. Kurven's
   App Review audit flagged exactly this kind of claim.
4. Danish first, then English inside `<div class="lang">`, on every page. A change to one
   language is a change to both. Danish is written as Danish, not translated word for word.
5. When the privacy policy or the terms change in substance, change the date at the top of
   that page.

## How the site is built

6. No build step, no GitHub Actions workflow, ever. Pages publishes the branch as it is.
7. No trackers, no analytics, no cookies, no external fonts, scripts or stylesheets. Everything
   is served from this repo.
8. Never delete `CNAME`. Never suggest an SPF record on `hugin.thore.me` (README, DNS).
9. Hugin's own look is only its name and its accent colour (`--accent` in `style.css`). The
   rest follows `~/code/kurven-website`; keep the two alike.

## Git

10. Commit with a message that says what changed on the site. A push to `main` publishes it
    within a minute, so push only when Thore asks for it.

## Resource rules (many agents run in parallel on this machine)
- Never start a watch mode or a dev server that outlives your task.
- Stop any server or background process you started before finishing.
