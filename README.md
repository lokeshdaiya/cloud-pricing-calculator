# Cloud pricing calculator skill for Azure and AWS

**Describe your architecture. Get back a filled-in estimate on Microsoft's or Amazon's own pricing calculator, with a link you can send to a client.**

```
npx skills add lokeshdaiya/cloud-pricing-calculator
```

Works with Claude Code, Cursor, Codex and other agents that support skills. Then ask in plain words:

> Price this on Azure for Dev, QA and Prod in Central India: App Service, PostgreSQL with HA in Prod, 500 GB of blob storage.

> Make me an AWS calculator link for 5 million Lambda requests a month and 500 GB in S3, Mumbai region.

> The client doubled their storage. Update the estimate and give me a new link.

![An estimate built by the skill in the AWS Pricing Calculator](docs/aws-estimate-example.png)

*Built from [`examples/aws-serverless-web-app.json`](skills/cloud-pricing-calculator/examples/aws-serverless-web-app.json)
without a click.*

## What you get

1. A share link to the estimate on azure.microsoft.com or calculator.aws (Azure needs a Microsoft sign-in once).
2. The calculator's own export: Excel for Azure; CSV, JSON or PDF for AWS.
3. Monthly cost per service, and totals, as JSON.
4. A screenshot of each estimate.
5. Optionally, the Azure estimate saved in your Microsoft account.

## Why not just ask the AI for a price?

A model answering from memory can quote an old or wrong rate. Skills that call a price API get current rates, but
the result is a table your client has to take on trust. This skill fills in the vendor's calculator itself, so the
reader can open the link and check every line. No prices are stored in the skill.

The estimate is also a small JSON file. When the design changes, edit the file and run it again instead of
retyping twenty lines for each environment.

Neither public calculator website has an API for creating a shareable estimate, so the skill works through a browser.
(AWS does offer an API for the separate calculator inside its Billing console, which needs an AWS account.)

## Install

### With the skills CLI (Claude Code, Cursor, Codex and other agents)

```
npx skills add lokeshdaiya/cloud-pricing-calculator
```

This uses the open [skills](https://skills.sh) installer and works with any agent it supports.

### As a Claude Code plugin

Inside Claude Code:

```
/plugin marketplace add lokeshdaiya/cloud-pricing-calculator
/plugin install cloud-pricing-calculator@cloud-pricing-calculator
```

Either way, the agent runs `npm install` in the skill folder the first time it needs the scripts.

### By hand

Copy `skills/cloud-pricing-calculator/` into `~/.claude/skills/` (personal) or `.claude/skills/` in a project,
then run `npm install` inside it.

### Browser

The scripts use Playwright's Chromium if installed (`npx playwright install chromium`), otherwise an installed
Chrome or Edge, or the executable in `CPC_BROWSER`.

## Use it directly

From `skills/cloud-pricing-calculator/`, after `npm install`:

```bash
# Azure: find product slugs and field names, then build
node scripts/azure-discover.js --search "postgres"
node scripts/azure-discover.js postgresql --select '{"tier":"generalpurpose"}'
node scripts/azure-build.js examples/azure-web-app.json --out out
node scripts/azure-build.js examples/azure-web-app.json --share --save   # opens a browser to sign in once

# AWS: find field labels, then build (share link included, no sign-in)
node scripts/aws-discover.js "AWS Lambda" --options
node scripts/aws-build.js examples/aws-serverless-web-app.json --out out
```

Spec formats, tested field names and pricing gotchas: [references/azure.md](skills/cloud-pricing-calculator/references/azure.md),
[references/aws.md](skills/cloud-pricing-calculator/references/aws.md). The workflow Claude follows is in [SKILL.md](skills/cloud-pricing-calculator/SKILL.md).

## Options

| Script | Option | Meaning |
|---|---|---|
| both builders | `--out <dir>` | output folder (default `out-azure/` or `out-aws/` next to the spec) |
| both builders | `--only "<name>"` | build only the estimate with this name |
| both builders | `--headed` | show the browser while it works |
| `azure-build.js` | `--share` | create a share link (needs a Microsoft account sign-in) |
| `azure-build.js` | `--save` | also save to "Saved estimates" in the account |
| `azure-build.js` | `--currency INR` | price in another currency the calculator offers |
| `azure-build.js` | `--profile <dir>` | where the sign-in is kept (default `~/.cloud-pricing-calculator/azure-profile`) |
| `aws-build.js` | `--no-share` | skip the public share link |

Exit codes: `0` success, `3` built but at least one field was not set (lines starting with `!` say which),
`1` failed, `2` usage error or no sign-in.

## Limits

1. These are live websites; a redesign can break a step. Fields are matched by name (Azure) or visible label
   (AWS) rather than layout, which survives most changes, and the discovery scripts show the current names.
2. Azure share and save need a Microsoft account. The script never handles credentials: you sign in yourself in
   the browser window it opens, and the session is kept in a local profile folder.
3. Anything the calculators don't price (third-party APIs, licences, support, people) has to be added separately.

## What it runs, sends and stores

- Runs a Chromium-family browser on your machine through `playwright-core`, its only npm dependency.
- Sends the services, sizes and estimate names in your spec to the Azure or AWS calculator website, and nowhere
  else. There is no telemetry in these scripts.
- An AWS share link is public to anyone who has it. Keep client names out of estimate names, or use `--no-share`.
- Stores results in your output folder and, for Azure share or save, your sign-in session in
  `~/.cloud-pricing-calculator/azure-profile`. Delete that folder to sign out.
- The calculators belong to Microsoft and AWS and have their own terms, including limits on automated use.
  Check that your use fits them.

## Something broke?

Run the discovery script for the service, then [open an issue](https://github.com/lokeshdaiya/cloud-pricing-calculator/issues)
with the lines starting with `!` and the service name. Working specs for services not yet in the examples are welcome
as pull requests.

If it saved you some retyping, a star helps other people find it.

## License

MIT. Not affiliated with or endorsed by Microsoft or Amazon Web Services.
