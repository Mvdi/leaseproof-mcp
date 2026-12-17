# LeaseProof MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mvdi-leaseproof-mcp-4eca2241/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mvdi-leaseproof-mcp-4eca2241)

Audit-ready lease accounting for **UK FRS 102 (2026 Section 20)**, **IFRS 16** and **ASC 842**, as a remote MCP server for Claude, ChatGPT, Cursor and any MCP client.

Ask in plain language and get the lease liability, right-of-use asset, full amortisation schedule, journal entries and an Excel workpaper with live formulas, computed to the cent.

- **Free web calculator (no sign-in):** https://leaseproof.pages.dev/#calculator
- **Server URL:** `https://leaseproof.pages.dev/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 + PKCE with dynamic client registration (your client handles it). `lease_classify` and 3 `lease_calculate` calls a day work without signing in.
- **Website:** https://leaseproof.pages.dev · [Setup guide](https://leaseproof.pages.dev/docs) · [25 worked examples](https://leaseproof.pages.dev/examples) · [Pricing](https://leaseproof.pages.dev/pricing): 50 free credits, no card · [Privacy](https://leaseproof.pages.dev/privacy) · [Terms](https://leaseproof.pages.dev/terms)

This repository has documentation and manifests only. The hosted server is operated by LeaseProof; there are no secrets or server code here.

## Install

### Claude (claude.ai, Claude Desktop)
Settings → Connectors → **Add custom connector** → name `LeaseProof`, URL `https://leaseproof.pages.dev/mcp` → Connect, and sign in with your email when asked.

### ChatGPT
Settings → Apps & Connectors → Advanced → turn on developer mode → **Create** → URL `https://leaseproof.pages.dev/mcp`, authentication **OAuth** → sign in. (Until LeaseProof is listed in the directory.)

### Cursor
One click: [Add LeaseProof to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=leaseproof&config=eyJ1cmwiOiJodHRwczovL2xlYXNlcHJvb2YucGFnZXMuZGV2L21jcCJ9)

Or add it to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "leaseproof": { "url": "https://leaseproof.pages.dev/mcp" }
  }
}
```

### Claude Code
```bash
claude mcp add --transport http leaseproof https://leaseproof.pages.dev/mcp
```

### Any MCP client / API key
Create a free account at https://leaseproof.pages.dev/account and send `Authorization: Bearer <your key>`.

## Tools

| Tool | What it does | Cost | Auth |
|---|---|---|---|
| `lease_classify` | ASC 842 finance/operating test (842-10-25-2); IFRS 16 / FRS 102 short-term and low-value exemptions, with paragraph references | Free | None |
| `lease_calculate` | Liability, right-of-use asset, full amortisation schedule and journal entries | 1 credit (3/day free without auth) | Optional |
| `lease_transition_frs102` | FRS 102 (2026) opening balances and transition journal, paras 1.44–1.55 | 3 credits | OAuth / key |
| `lease_remeasure` | Index change, term change, modification, partial termination | 3 credits | OAuth / key |
| `lease_workpaper_export` | Excel workpaper with live formulas (0 cached values) | 5 credits | OAuth / key |

All tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` and carry a `title`.

## Pricing: what credits unlock

You start with **50 free credits, no card**. Pay only when you need more; credits never expire and there is no subscription.

| Pack | Price | Credits | Per credit |
|---|---|---|---|
| Starter | $9 | 60 | $0.150 |
| Pro | $29 | 250 | $0.116 |
| Firm | $79 | 800 | $0.099 |

Credits are charged per tool call (see the Tools table). `lease_classify` is always free; 3 `lease_calculate` calls a day work with no account. A Pro pack covers, for example, 250 calculations, 83 FRS 102 transitions or remeasurements, or 50 Excel workpapers. [Buy credits](https://leaseproof.pages.dev/pricing) · Payments by Polar (merchant of record, handles VAT).

## Listings

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=leaseproof) · [Glama](https://glama.ai/mcp/servers/Mvdi/leaseproof-mcp) (browse the tools, check the quality score, test with [MCP Inspector](https://glama.ai/mcp/inspector)) · [Glama connector](https://glama.ai/mcp/connectors/dev.pages.leaseproof/mcp)

[![LeaseProof MCP connector](https://glama.ai/mcp/connectors/dev.pages.leaseproof/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/dev.pages.leaseproof/mcp)

## Try it

1. **IFRS 16 Illustrative Example 13** (`lease_calculate`, works without sign-in)
   > "Calculate an IFRS 16 lease: 10 annual payments of 50,000 in advance, incremental borrowing rate 5%, initial direct costs 20,000, lease incentive 5,000."
   Expected: liability **405,391.08** (PV of all 10 payments), **355,391.08** after the day-1 payment, right-of-use asset **420,391.08**, total interest **94,608.92**, year-6 closing liability **186,162.39**. Matches IFRS 16 IE13 (€355,391 / €420,391 / €186,162).
2. **ASC 842 classification** (`lease_classify`, free, no sign-in)
   > "Classify under ASC 842: 60-month equipment lease, remaining economic life 72 months, PV of payments 95,692.29, fair value 125,000."
   Expected: **finance**. Criterion (c) is met (term = 83.3% of economic life, against the 75% guideline); criterion (d) is not met (PV = 76.6% of fair value, against the 90% guideline).
3. **ASC 842 operating lease** (`lease_calculate`)
   > "ASC 842 operating lease: 5 annual payments of 100,000 in arrears, rate 6%, initial direct costs 5,000, incentive 15,000. Give me the single lease cost."
   Expected: liability **421,236.38**, ROU asset **411,236.38**, straight-line lease cost **98,000.00** a year; both balances end at 0.00.
4. **FRS 102 (2026) transition** (`lease_transition_frs102`, needs sign-in, 3 credits)
   > "We adopt revised FRS 102 on 1 January 2026. Former operating lease: 20 quarterly payments of £10,000 in advance remaining, obtainable borrowing rate 6.5% (effective), accrued rent £10,000. Give me the transition journal."
   Expected: lease liability **£172,927.00**, ROU asset **£162,927.00**, retained earnings 0.00, Q1 interest **£2,585.37**. Cross-checked against Innate's published example (£172,927 / £162,927).
5. **IFRS 16 CPI remeasurement, IE14A** (`lease_remeasure`, needs sign-in, 3 credits)
   > "10-year IFRS 16 lease, 50,000 a year in advance at 5%. At the start of year 3, CPI moves the payment to 54,000. Remeasure."
   Expected: liability before **339,318.66**, after **366,464.16**, ROU asset adjustment **+27,145.50**, discount rate unchanged at 5% (IFRS 16.43).

## Worked examples

Every figure on these pages is computed by the engine at build time:

- FRS 102 (2026): [transition of an office lease](https://leaseproof.pages.dev/examples/frs-102-2026-transition-office-lease) · [warehouse with prepaid rent and incentive](https://leaseproof.pages.dev/examples/frs102-2026-warehouse-lease-transition) · [van fleet](https://leaseproof.pages.dev/examples/frs102-2026-company-van-fleet-transition) · [low-value exemption](https://leaseproof.pages.dev/examples/frs102-2026-low-value-asset-exemption) · [short-term exemption](https://leaseproof.pages.dev/examples/frs102-2026-short-term-lease-exemption) · [quarter-day schedule](https://leaseproof.pages.dev/examples/frs102-2026-quarterly-rent-advance-schedule) · [rent review](https://leaseproof.pages.dev/examples/frs102-2026-rent-review-remeasurement) · [break clause](https://leaseproof.pages.dev/examples/frs102-2026-break-clause-reassessment) · [31 March 2027 year end](https://leaseproof.pages.dev/examples/frs102-2026-year-end-31-march-2027)
- IFRS 16: [IE13 office lease](https://leaseproof.pages.dev/examples/ifrs-16-office-lease-example) · [IE14A CPI](https://leaseproof.pages.dev/examples/ifrs-16-cpi-rent-increase-remeasurement) · [IE17 partial termination](https://leaseproof.pages.dev/examples/lease-partial-termination-example) · [rent-free and step-up](https://leaseproof.pages.dev/examples/ifrs16-rent-free-period-and-step-up) · [IDC and incentive](https://leaseproof.pages.dev/examples/ifrs16-initial-direct-costs-and-incentive) · [CPI in year 3](https://leaseproof.pages.dev/examples/ifrs16-cpi-index-linked-remeasurement) · [40% scope reduction](https://leaseproof.pages.dev/examples/ifrs16-partial-termination-scope-reduction) · [term extension](https://leaseproof.pages.dev/examples/ifrs16-lease-term-extension-modification) · [equipment with RVG](https://leaseproof.pages.dev/examples/ifrs16-equipment-lease-monthly-arrears)
- ASC 842: [operating lease](https://leaseproof.pages.dev/examples/asc-842-operating-lease-example) · [operating vs finance](https://leaseproof.pages.dev/examples/asc842-operating-vs-finance-classification) · [retail free rent and TI](https://leaseproof.pages.dev/examples/asc842-retail-lease-free-rent-and-ti-allowance) · [finance lease schedule](https://leaseproof.pages.dev/examples/asc842-finance-lease-monthly-schedule) · [straight-line expense](https://leaseproof.pages.dev/examples/asc842-operating-lease-straight-line-expense) · [term extension](https://leaseproof.pages.dev/examples/asc842-lease-modification-term-extension) · [short-term election](https://leaseproof.pages.dev/examples/asc842-sublease-and-short-term-exemption)

## Accuracy

Verified to the cent against IFRS 16 Illustrative Examples 13, 14A and 17 and published FRS 102 transition examples. Payments and each period's interest are rounded to the cent; the final period absorbs the residual so the liability ends at exactly 0.00. Excel workpapers contain live formulas and 0 cached values.

Calculations are informational and are not an accounting determination. Confirm lease term, discount rate and classification with your accountant or auditor.

## Support, privacy and terms

- Support: [leaseproof.support@gmail.com](mailto:leaseproof.support@gmail.com)
- [Privacy policy](https://leaseproof.pages.dev/privacy) · [Terms of service](https://leaseproof.pages.dev/terms)
- Payments are processed by Polar Software Inc. (polar.sh) as merchant of record; LeaseProof never stores card numbers.
- Official MCP Registry name: `dev.pages.leaseproof/mcp` ([registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=leaseproof))

## License

MIT for the contents of this repository (documentation and manifests). The hosted LeaseProof service is subject to its own terms.
