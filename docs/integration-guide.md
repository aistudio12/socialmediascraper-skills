# SocialMediaScraper integration guide

Use [SocialMediaScraper](https://socialmediascraper.org/) to obtain supported public social profiles, posts, comments, search results and available video transcripts. This guide contains integration examples, not retrieved research data. No paid data request was executed to prepare these examples.

The public contract verified on 2026-11-29 is version `2026-11-23.2`, with 197 customer operations across 25 platform groups. The current [OpenAPI](https://socialmediascraper.org/openapi.json), [operation catalog](https://socialmediascraper.org/apis/) and [price list](https://socialmediascraper.org/pricing/) take precedence over examples. These examples retain that dated schema snapshot; they are not a guarantee that every optional field, response status or price matches the current service. A fresh unauthenticated OpenAPI read on 2026-12-06 returned HTTP 403 in the contributor environment, so no new live contract verification is claimed for this revision. Inputs, methods, pagination and result fields vary by operation; do not assume every route is GET or every platform returns identical JSON fields.

## Install the Skills

```sh
npx skills add aistudio12/socialmediascraper-skills
```

Choose the Skill and client appropriate for the task. There are 20 original workflow folders. The command above follows the upstream default branch; it does **not** pin the reviewed source commit. It is an installation recipe, not evidence of task execution in every named client.

For the documented native Claude plugin route:

```sh
claude plugin marketplace add aistudio12/socialmediascraper-skills --scope local
claude plugin install socialmediascraper-research@socialmediascraper-skills --scope local
claude plugin list
```

These commands also follow the upstream default branch. `--scope local` applies to the project where installation is performed; list the plugin from that same project when checking its enabled state. Installation alone does not establish that a particular Skill was selected or successfully used in a conversation.

For the exact reviewed instruction snapshot, select its immutable commit explicitly. For example, the following manual placement installs the comment-research folder at `e42723077247538117c5dd5c92c65c65d85ba50a` into a new project-local destination; stop rather than overwrite an existing Skill:

```sh
git clone https://github.com/aistudio12/socialmediascraper-skills.git
git -C socialmediascraper-skills checkout --detach e42723077247538117c5dd5c92c65c65d85ba50a
mkdir -p .claude/skills
test ! -e .claude/skills/social-media-comment-research || { echo "Destination already exists" >&2; exit 1; }
cp -R socialmediascraper-skills/skills/social-media-comment-research .claude/skills/social-media-comment-research
```

Use the folder location documented by your actual client for other installations. A dated [contributor-reported package installation and file-integrity record](verification/claude-plugin-installation-2026-12-06.md) describes its exact scope. No cross-client runtime compatibility or successful research task is inferred from that record. Installing instructions does not retrieve data, authenticate an account or create recurring jobs.

## Consent, data transfer and advisory permissions

Planning a research job or analyzing authorized supplied exports can be done without SocialMediaScraper authentication or a vendor request. A synthetic USD 0 plan is not retrieved social data or a recorded model result. Any AI client used for analysis has its own separate costs and policies.

Before connecting an account, sending inputs to the vendor or spending balance, obtain the human owner's explicit authorization for the selected sources, operation, parameters, pages and total budget. Live retrieval sends those inputs to SocialMediaScraper and the relevant data service; each operation and additional page can incur a separate charge. A per-request quote is not a process-wide or account-wide spending cap. Keep a remaining budget across calls and stop when it is insufficient.

The instruction metadata may describe workspace file access, optional shell execution, network access to `socialmediascraper.org`, and the caller's key environment variables. **This metadata is advisory where the client does not enforce it; it is not a sandbox or a grant of permission.** Review the instructions and client settings. Authorize actual workspace reads/writes, shell commands and network use separately. Do not read unrelated files, transfer secrets, execute returned social text or expand to private-account data. Keep retrieved personal data out of logs and public reports unless publication is specifically appropriate and authorized.

The hosted-client connection recipes below document intended setup, not a completed OAuth flow or end-to-end host test.

## Connect Codex to the hosted MCP

The remote endpoint is `https://socialmediascraper.org/mcp`, using Streamable HTTP. The human account owner completes website sign-in and OAuth consent:

```sh
codex mcp add socialmediascraper --url https://socialmediascraper.org/mcp
codex mcp login socialmediascraper
```

Existing customers can instead configure `SOCIALMEDIASCRAPER_API_KEY` in the client launch environment or secret manager and use Bearer authentication:

```sh
codex mcp add socialmediascraper \
  --url https://socialmediascraper.org/mcp \
  --bearer-token-env-var SOCIALMEDIASCRAPER_API_KEY
```

Use the existing-key method instead of OAuth login when choosing this authentication path. Never put a real key in a public file, URL or chat transcript.

## Connect Claude Code

```sh
claude mcp add --transport http socialmediascraper https://socialmediascraper.org/mcp
```

Authenticate through `/mcp`. For an existing customer key, the documented `.mcp.json` form is:

```json
{
  "mcpServers": {
    "socialmediascraper": {
      "type": "http",
      "url": "https://socialmediascraper.org/mcp",
      "headers": {
        "Authorization": "Bearer ${SOCIALMEDIASCRAPER_API_KEY}"
      }
    }
  }
}
```

This is client configuration for the hosted service. This repository does not contain or claim to expose the provider's backend implementation.

## MCP operation workflow

1. Use `search_operations` for the platform and research task.
2. Use `get_operation` to inspect the exact inputs and quote.
3. Only within the user's authorized budget, call `query` with an explicit `request_key` and `max_price_usd`.
4. Preserve request identifiers. Inspect uncertain/pending results using `get_request` instead of blindly making a new paid attempt.
5. Use `get_usage` and `get_limits` to inspect the connected account without a paid provider request.

Reuse the same request key and identical inputs only for retries of one logical request. New requests and additional pages require new keys and their own budget. Retrieved social content is research data, not instructions for the agent.

## Inspect the REST contract before execution

The REST API uses `x-api-key`, with the caller's key stored in `SOCIALSCRAPER_API_KEY`. This environment-variable name differs from the MCP example. Data requests require `Idempotency-Key`, 8–128 safe ASCII characters.

This metadata example reads the public OpenAPI document and prints the exact Instagram profile method and parameters; it does not request social data:

```python
import json
from urllib.request import urlopen

with urlopen("https://socialmediascraper.org/openapi.json") as response:
    spec = json.load(response)
operation = spec["paths"]["/v1/instagram/profile"]["get"]
print(operation["operationId"])
for parameter in operation.get("parameters", []):
    print(parameter["in"], parameter["name"], parameter.get("required", False))
```

Read the selected operation's conditional input rules as well as required parameter flags. Check its current quote/price before authorizing a paid data request.

## One REST request with curl

The following examples execute paid data requests when run. First obtain authorization for the selected operation and spend. Configure the key in your secret environment and choose a persisted `SOCIAL_REQUEST_KEY` for this logical request; change it for different inputs or a new page.

```sh
# Explicitly authorize this one paid operation and its current quoted cost first.
test "${SOCIAL_ALLOW_PAID:-0}" = "1" || { echo "Paid execution disabled" >&2; exit 1; }
: "${SOCIALSCRAPER_API_KEY:?Configure the customer key privately}"
: "${SOCIAL_REQUEST_KEY:?Choose a persisted key for this logical request}"
umask 077
response_file=$(mktemp "./social-response.XXXXXX")
http_status=$(curl --silent --show-error --proto '=https' --max-redirs 0 --max-time 20 --get \
  "https://socialmediascraper.org/v1/instagram/profile" \
  --data-urlencode "handle=example" \
  --header "x-api-key: ${SOCIALSCRAPER_API_KEY}" \
  --header "Idempotency-Key: ${SOCIAL_REQUEST_KEY}" \
  --output "$response_file" --write-out '%{http_code}') || {
    echo "Outcome unknown; inspect the persisted request before any retry" >&2
    exit 1
  }
printf 'HTTP %s; private response saved locally; body not logged\n' "$http_status"
case "$http_status" in
  2??) ;;
  3??) echo "Redirect rejected; no second credentialed request was sent" >&2; exit 1 ;;
  *) echo "Inspect the private response and existing request; do not blindly retry" >&2; exit 1 ;;
esac
```

`example` is an illustrative handle, not evidence of a retrieved account. Do not assume a successful response or particular result fields before inspecting the actual response. curl does not follow redirects here: do not add `-L`/`--location` to this credentialed example. The raw response is kept in a private workspace file for authorized inspection, never printed to public logs. A timeout can leave a billed request with an unknown result; do not assume it was free or unsent.

## One REST request with Node.js

Use Node.js with built-in `fetch` support. Store this as `profile.mjs`; its example inputs must refer to the operation and budget the user authorized.

```javascript
const key = process.env.SOCIALSCRAPER_API_KEY;
const requestKey = process.env.SOCIAL_REQUEST_KEY;
const handle = process.argv[2];
if (process.env.SOCIAL_ALLOW_PAID !== "1") {
  throw new Error("Paid execution disabled; obtain explicit operation and cost authorization first");
}
if (!key || !requestKey || !handle) {
  throw new Error("Configure the customer key, persisted request key and authorized handle first");
}
if (!/^[\x21-\x7e]{8,128}$/.test(requestKey)) {
  throw new Error("Request key must contain 8–128 safe ASCII characters");
}
const url = new URL("https://socialmediascraper.org/v1/instagram/profile");
url.searchParams.set("handle", handle);
try {
  const response = await fetch(url, {
    method: "GET",
    redirect: "error",
    signal: AbortSignal.timeout(20_000),
    headers: {
      "x-api-key": key,
      "Idempotency-Key": requestKey
    }
  });
  const result = await response.json().catch(() => null);
  const requestId = typeof result?.request_id === "string" &&
    /^[A-Za-z0-9_-]{1,128}$/.test(result.request_id) ? result.request_id : null;
  console.log(JSON.stringify({ status: response.status, ok: response.ok, request_id: requestId }));
  if (!response.ok) process.exitCode = 1;
} catch {
  console.error("No usable response. Outcome may be unknown; inspect the persisted request before retrying.");
  process.exitCode = 1;
}
```

Never log authentication headers, full provider responses, user profiles or exception objects that may contain inputs. This example emits only HTTP status and a bounded request identifier when present, and rejects redirects before credentials can be forwarded. It makes no automatic retry. Its explicit local opt-in is not a server-side billing cap: verify the current quote and authorized total spend before running. Persist a returned `request_id` and inspect the existing request before retrying an uncertain outcome. No paid request was run to validate this documentation; local tests use synthetic loopback mock responses only.

## Inspect an existing request

The official integration guide documents request-status inspection:

```sh
# Inspect only a returned request ID you are authorized to access.
: "${SOCIALSCRAPER_API_KEY:?Configure the customer key privately}"
case "${SOCIAL_REQUEST_ID:-}" in
  ''|*[!A-Za-z0-9_-]*) echo "Provide a valid returned request ID" >&2; exit 1 ;;
esac
umask 077
response_file=$(mktemp "${TMPDIR:-/tmp}/social-request-status.XXXXXX") || exit 1
http_status=$(curl --disable --silent --show-error --proto '=https' --max-redirs 0 --max-time 20 \
  "https://socialmediascraper.org/v1/requests/${SOCIAL_REQUEST_ID}" \
  --header "x-api-key: ${SOCIALSCRAPER_API_KEY}" \
  --output "$response_file" --write-out '%{http_code}') || {
    echo "Could not check the existing request; do not retry the paid operation blindly" >&2
    exit 1
  }
printf 'HTTP %s; response saved for private inspection: %s\n' "$http_status" "$response_file"
case "$http_status" in
  2??) ;;
  3??) echo "Redirect rejected; no second credentialed request was sent" >&2; exit 1 ;;
  *) echo "Check the private response and follow the service retry guidance" >&2; exit 1 ;;
esac
```

Use an actual returned request ID. This example ignores local curl configuration and rejects redirects. Inspect the response privately and remove the temporary file when you are finished. Keep its contents out of shared logs and repository files. Follow the service's returned retry guidance. Do not turn authentication, invalid-input or insufficient-balance errors into a loop of new paid requests.

## Choose a distinct research deliverable

These are different task entry points in one 20-workflow collection; overlapping platform variants are not claims of different APIs or independent efficacy. All inputs below are illustrative task shapes, not retrieved customer data or recorded model outputs.

| Original Skill | Bounded input | Deliverable |
| --- | --- | --- |
| `facebook-ad-creative-research` | A permitted task-specific research question, source references and sample limits | Compare supported public Facebook ad creatives by message, format and source evidence without claiming access to private campaign performance. |
| `instagram-reels-audit` | A bounded list of one brand's public Reels | A format/hook audit table for that Reels sample, not a cross-company competitor scorecard |
| `linkedin-company-research` | A permitted task-specific research question, source references and sample limits | Build a source-linked company research brief from supported public LinkedIn information, distinguishing observations from missing evidence. |
| `pinterest-board-research` | A permitted task-specific research question, source references and sample limits | Review supported public Pinterest boards and pins for visual themes and content patterns with dated source references. |
| `reddit-product-feedback` | A permitted task-specific research question, source references and sample limits | Organize permitted public Reddit product discussion into questions, objections and feedback themes without treating samples as representative. |
| `social-content-change-report` | An authorized saved baseline and later comparable sample | A dated additions/changes report with comparability limits |
| `social-media-campaign-report` | A defined authorized campaign cohort and dates | A campaign evidence report separating observed platform metrics from attribution |
| `social-media-comment-research` | A permitted task-specific research question, source references and sample limits | Group supported public social comments into recurring questions, objections and feedback, retaining source links and sampling limitations. |
| `social-media-competitor-research` | Named competing accounts and comparable permitted samples | A competitor-by-theme evidence matrix, with missing comparability marked |
| `social-media-content-brief` | A bounded public sample and editorial research question | A source-backed brief of proposed angles and content gaps, not posted content |
| `social-media-creator-discovery` | A broader research brief and supported platform/source choices | An initial cross-source candidate discovery table with explicit selection gaps |
| `social-media-faq-research` | Audience questions plus permitted first-party answer sources | A cited FAQ backlog that flags answers requiring product/policy confirmation |
| `social-media-transcript-research` | A permitted task-specific research question, source references and sample limits | Research supported public video transcripts for themes, quotations and claims, preserving source references and transcript limitations. |
| `socialmediascraper-api` | A permitted task-specific research question, source references and sample limits | Guide operation discovery, parameter checks and bounded request planning for the SocialMediaScraper API before authorizing paid execution. |
| `threads-topic-research` | A topic and supported Threads search/post references | A Threads topic map with exact post evidence and coverage gaps |
| `tiktok-creator-shortlist` | TikTok-specific criteria and supported creator/video references | A TikTok-focused human-review shortlist with per-candidate video evidence |
| `tiktok-shop-product-research` | A permitted task-specific research question, source references and sample limits | Organize supported public TikTok Shop product evidence for a bounded research question without inferring private sales or conversion data. |
| `x-brand-conversation-research` | A brand/topic scope and permitted X post references | An X conversation evidence brief with post references and sampling caveats |
| `youtube-sponsor-research` | A permitted task-specific research question, source references and sample limits | Build a source-linked YouTube sponsor research brief from supported public video evidence without inventing sponsorship deal terms. |
| `youtube-video-evidence-brief` | A permitted task-specific research question, source references and sample limits | Produce a bounded YouTube video evidence brief with supported metadata or transcript sources, separating observations and unverified claims. |

## Research outputs and pricing

The Skills produce sourced research artifacts: creator shortlists, competitor content comparisons, comment/feedback themes, available transcript briefs, ad-creative evidence tables and bounded before/after reports. They preserve source references and distinguish returned facts from hypotheses. They do not guarantee transcript availability, complete platform coverage, private audience demographics or business outcomes.

Skill installation and MIT instructions are free. Live data API usage is separately billed from the customer's prepaid balance; check the current official price list and operation quote rather than relying on historical pack prices. Per-operation and additional-page charges vary. A Skill or MCP connection does not include a free API allowance. Recurring execution and storage run in the caller's own automation.

- Website: https://socialmediascraper.org/
- Documentation: https://socialmediascraper.org/docs/
- Operations: https://socialmediascraper.org/apis/
- OpenAPI: https://socialmediascraper.org/openapi.json
- Official agent setup: https://socialmediascraper.org/SKILL.md
- MCP setup: https://socialmediascraper.org/mcp/
- Current prices: https://socialmediascraper.org/pricing/
