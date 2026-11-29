---
name: ghunt-email-osint
description: "Use when the user wants to find the Google account behind a Gmail address. Runs the GHunt Email OSINT - Find the Google Account Behind a Gmail Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# GHunt Email OSINT - Find the Google Account Behind a Gmail

Reverse a Gmail or any email to its public Google Account with GHunt: name, photo, Gaia ID, Google services, Maps reviews, public Calendar. BYOK.

Follow this plan. It is the README prompt, in the user's words:

> Find the Google account behind a Gmail address with GHunt Email OSINT (anshumanatrey/ghunt-email-osint).
> 1. Ask me for the email addresses, and for my GHunt auth token, which the run needs. Confirm the list.
> 2. Run ONE lookup with all the emails together. No test runs, no repeats.
> 3. Fetch every result the run returns and show it all: for each email, the Google account ID, name, photo, last profile edit, Maps reviews and photos, and any other public Google data found.

## Using the tool

- The `ghunt-email-osint` MCP server (`https://mcp.apify.com?tools=anshumanatrey/ghunt-email-osint`) runs the Apify actor `anshumanatrey/ghunt-email-osint`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- No Apify account yet: https://apify.com/anshumanatrey/ghunt-email-osint?fpr=free-access (Try for free: $5 of free usage every month, no card).
