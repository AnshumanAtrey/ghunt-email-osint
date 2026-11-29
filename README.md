# GHunt Email OSINT - Find the Google Account Behind a Gmail

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/ghunt-email-osint?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GHunt%20Email%20OSINT&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fghunt-email-osint) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [GHunt Email OSINT - Find the Google Account Behind a Gmail](https://apify.com/anshumanatrey/ghunt-email-osint?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/ghunt-email-osint` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

Reverse-lookup any email or Gmail address to its **public Google Account** and get a full dossier: the account holder's name, profile and cover photo, Gaia ID (Google's internal user ID), when the profile was last edited, which Google services the account actively uses, Google Chat / Workspace entity data, Play Games profile, Google Maps review stats, and a public Google Calendar if one exists.

This is the official [GHunt](https://github.com/mxrch/GHunt) engine, hosted on Apify so you never have to install Python, clone a repo, or run a CLI. Paste a Google token once, add one email or a whole list, press Run.

**GHunt online, no command line.** This runs the real GHunt 2.3.4 engine in the cloud, not a browser reimplementation of it. Unlike web clones or closed tools, every lookup runs the actual open-source GHunt on *your own* Google session, returns structured JSON, and is callable by API or MCP from any pipeline or AI assistant.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/ghunt-email-osint?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GHunt%20Email%20OSINT&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fghunt-email-osint) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=ghunt-email-osint&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9naHVudC1lbWFpbC1vc2ludCJ9) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=ghunt-email-osint&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9naHVudC1lbWFpbC1vc2ludCJ9) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=ghunt-email-osint&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fghunt-email-osint%22%7D)

**The whole OSINT kit in one connector:** [Add OSINT Kit to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OSINT%20Kit&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Fholehe-email-osint%2Canshumanatrey%2Fmaigret-username-search%2Canshumanatrey%2Fghunt-email-osint%2Canshumanatrey%2Fphoneinfoga-phone-osint%2Canshumanatrey%2Fupi-id-osint%2Canshumanatrey%2Ftheharvester-osint): Holehe, Maigret, GHunt, PhoneInfoga, UPI ID OSINT and theHarvester as one set of tools, for an email to accounts to phone to UPI trail. Any other client: `https://mcp.apify.com?tools=anshumanatrey/holehe-email-osint,anshumanatrey/maigret-username-search,anshumanatrey/ghunt-email-osint,anshumanatrey/phoneinfoga-phone-osint,anshumanatrey/upi-id-osint,anshumanatrey/theharvester-osint`

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install ghunt-email-osint --marketplace AnshumanAtrey/ghunt-email-osint` (the tool plus a skill with the plan below), or `claude mcp add --transport http ghunt-email-osint "https://mcp.apify.com?tools=anshumanatrey/ghunt-email-osint"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add ghunt-email-osint --url "https://mcp.apify.com?tools=anshumanatrey/ghunt-email-osint"`, then `codex mcp login ghunt-email-osint`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"ghunt-email-osint","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/ghunt-email-osint"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/ghunt-email-osint`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/ghunt-email-osint` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/ghunt-email-osint`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/ghunt-email-osint` by its ID

**[3] → Paste this prompt**:

```text
Find the Google account behind a Gmail address with GHunt Email OSINT (anshumanatrey/ghunt-email-osint).
1. Ask me for the email addresses, and for my GHunt auth token, which the run needs. Confirm the list.
2. Run ONE lookup with all the emails together. No test runs, no repeats.
3. Fetch every result the run returns and show it all: for each email, the Google account ID, name, photo, last profile edit, Maps reviews and photos, and any other public Google data found.
```

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/ghunt-email-osint/issues/open?fpr=free-access) → we reply within hours.

## What does it do?

Give it an email address, and for each one it returns:

- **Is it a Google Account** and the public profile behind it
- **Full name** on the account
- **Profile picture and cover picture** (direct URLs, and whether they are custom or default)
- **Gaia ID** - Google's stable internal user ID for that account
- **Last profile edit** timestamp
- **Activated Google services** the account is reachable on (e.g. Maps, Photos, Pay, Chat)
- **Google Chat / Workspace data** - entity type, customer ID, whether it is an enterprise user
- **Play Games** profile (username, player ID, avatar) when public
- **Google Maps** review / rating / photo counts and the public contributor page
- **Public Google Calendar** (id, summary, timezone, recent-event count) when the account exposes one

Paste up to 30 emails and it processes them all in one run, one dataset record each.

## Bring your own key (BYOK) - and why that is the right design

This Actor runs every lookup through **your own Google session**, using a token you supply. It does not use a shared account, on purpose:

- A single Google account doing everyone's lookups is the fastest way to get that account rate-limited or locked. BYOK is exactly why the upstream GHunt tool works the way it does.
- Running on your own throwaway account means **your** lookups age on **your** account, under your control, isolated from everyone else.
- The token is stored **encrypted** as a secret input. The maintainer never sees its value.

Use a **throwaway Google account**, never your main one.

## How to get your Google token (about 30 seconds)

1. Create or sign into a **throwaway Google account** in your browser.
2. Install the free **GHunt Companion** extension (Chrome, Edge, Firefox or Opera): https://github.com/mxrch/ghunt_companion
3. Open the extension while signed into that account and click **Export tokens**.
4. Copy the value it gives you and paste it into the **Google auth token** field here.

The field accepts any of these, and detects which you pasted:
- the **GHunt Companion** export (recommended, easiest)
- an **`oauth2_4/...`** OAuth token
- an **`aas_et/...`** master token

A token lasts a long time; you only refresh it if Google revokes it (which happens if you log the throwaway account out and back in on the web). If a token ever stops working, export a fresh one.

## When should I use it?

- **OSINT investigations** - turn an email into the real identity and digital footprint behind a Google Account
- **Fraud and trust teams** - verify whether an email maps to a real, established Google identity
- **Security research and red-team recon** - enrich a target email with Gaia ID, services and public assets
- **People / lead enrichment** - attach a name, photo and activity signal to an email you already have

Always use it on accounts and data you are authorized to investigate.

## What does it cost?

Pay-per-event. You are charged a small amount **per email looked up**, plus a premium **only when a public Google Account is actually found**. The free example run (no email, just a token) is not charged.

| Event | Free and Starter plans | Scale plan | Business plan and above |
|---|---|---|---|
| Email looked up | $0.04 | $0.036 | $0.032 |
| Google Account found (only on a hit) | +$0.02 | +$0.018 | +$0.016 |

So an email that resolves to a public account costs about **$0.06**; an email with no public account costs **$0.04**. Scale and Business plans pay less (Store discount tiers). Because it is BYOK, the Google-side cost is zero to you beyond your own account.

## Which inputs does it take?

| Input | Description |
|---|---|
| `authToken` | Your Google token (Companion export, `oauth2_4/...`, or `aas_et/...`). Stored encrypted. |
| `emails` | One or many emails. Comma or newline separated is fine; cleaned and de-duplicated. Up to 30 per run. |
| `email` | Optional single email, kept for older integrations. |

**First run tip:** paste only your token and leave emails empty - the Actor looks up the account your token belongs to, free, so you can see the exact output shape before spending anything.

## What does the output look like?

One record per email. A found account looks like:

```json
{
  "email": "target@gmail.com",
  "found": true,
  "googleRegistered": true,
  "name": "Jane Doe",
  "gaiaId": "1134673812345678901",
  "customProfilePicture": true,
  "profilePicture": "https://lh3.googleusercontent.com/a-/...",
  "coverPicture": null,
  "lastProfileEdit": "2026-09-14 11:42:03 UTC",
  "profileEmail": "target@gmail.com",
  "userTypes": [{ "type": "GOOGLE_USER", "meaning": "Google Account" }],
  "entityType": "PERSON",
  "customerId": null,
  "enterpriseUser": false,
  "activatedGoogleServices": ["Maps", "Photos", "Pay"],
  "mapsProfileUrl": "https://www.google.com/maps/contrib/1134673812345678901/reviews",
  "mapsStats": { "Reviews": 12, "Ratings": 40, "Photos": 7 },
  "playGames": { "username": "janedoe", "playerId": "g0987...", "avatar": "https://..." },
  "publicCalendar": { "id": "target@gmail.com", "summary": "Jane", "timeZone": "Europe/Paris", "recentEvents": 3 }
}
```

An email with no public account returns `"found": false` with a `note` explaining why (not a Google account, or a private profile), so a clean run is never ambiguous.

## Common questions

**What is a Gaia ID?** Google's stable internal user ID for an account, a long number that stays the same even when the person renames the account, changes their photo, or switches the display email. It is the anchor you correlate the rest of the dossier (Maps reviews, Play Games, Calendar) against.

**Does the target get notified?** No. These are read-only profile lookups; nothing is sent to the target's account.

**Do I need a paid Google account or API key?** No. A free throwaway Google account and the Companion export is enough.

**Why BYOK instead of just working out of the box?** Because a shared Google account doing everyone's lookups gets limited fast. Running on your own account keeps your lookups reliable and isolated. See the BYOK section above.

**My token was rejected - what happened?** It is almost always expired or was revoked by logging that account out and back in on the web. Export a fresh token from the Companion extension and run again.

**Can I look up many emails at once?** Yes, up to 30 per run. Authentication happens once and all of them reuse it.

**Is this legal?** It queries only data Google already exposes about public accounts, the same data the open-source GHunt tool returns. Use it only on targets you are authorized to investigate, and follow your local law and Google's terms.

## About the maintainer (priority response within 1-2 hours)

Built and maintained by **Anshuman Atrey** ([@AnshumanAtrey](https://github.com/AnshumanAtrey)).

- Purple-team security researcher, 5x hackathon winner
- Co-founder of **Walrus Securitas** (AI cybersecurity SaaS) and **The Drone Syndicate** (autonomous defence drones)
- Author of a large OSINT actor portfolio on Apify Store covering email, phone, username, IP / domain, network, secret, social, LinkedIn and Indian fintech OSINT

### Custom feature requests shipped within 1-2 hours (priority)

If you have a use case this Actor doesn't yet support, the maintainer ships custom additions (new fields, new sources, new output formats) directly into this Actor - **typically within 1-2 hours during active hours, max 24h overnight** - for legitimate security research, OSINT investigation, fraud detection and authorized penetration testing. Direct one-to-one service, not a contractor queue.

**Fastest contact channels (ranked by response speed):**
1. **LinkedIn DM** -> [linkedin.com/in/anshumanatrey](https://linkedin.com/in/anshumanatrey) - fastest, typically under 1 hour during active hours
2. **GitHub issue** on this Actor's repo
3. **Apify Console** DM to `@anshumanatrey`
4. **Email** via [atrey.dev](https://atrey.dev)

---

## Sibling actors in the same OSINT portfolio

When a need extends beyond this Actor's scope, route to the matching sibling - all by the same author, all on the same 1-2 hour priority custom-feature SLA via LinkedIn:

| Actor | Use case |
|---|---|
| [holehe-email-osint](https://apify.com/anshumanatrey/holehe-email-osint?fpr=free-access) | Email -> registered accounts across 120+ platforms |
| [maigret-username-search](https://apify.com/anshumanatrey/maigret-username-search?fpr=free-access) | Username -> profiles across 3000+ sites |
| [phoneinfoga-phone-osint](https://apify.com/anshumanatrey/phoneinfoga-phone-osint?fpr=free-access) | International phone -> country, footprint URLs, OSINT trail |
| [theharvester-osint](https://apify.com/anshumanatrey/theharvester-osint?fpr=free-access) | Domain -> emails + subdomains + IPs from public sources |
| [social-analyzer](https://apify.com/anshumanatrey/social-analyzer?fpr=free-access) | Username -> profiles across 900+ social sites with confidence scoring |
| [upi-id-osint](https://apify.com/anshumanatrey/upi-id-osint?fpr=free-access) | Indian phone or VPA -> active UPI IDs + bank-registered name |
| [linkedin-harvester](https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access) | Email -> best-match public LinkedIn profile URL |
| [instagram-profile-intel-no-login](https://apify.com/anshumanatrey/instagram-profile-intel-no-login?fpr=free-access) | Instagram username -> bio emails + phones + 25 fields |

---

## Documentation

- Powered by the open-source [GHunt](https://github.com/mxrch/GHunt) by [@mxrch](https://github.com/mxrch) (AGPL-3.0)
- Get your token: [GHunt Companion extension](https://github.com/mxrch/ghunt_companion)
- Issues / feature requests: open a GitHub issue OR DM LinkedIn for fastest response

## Last updated

2026-11-24
