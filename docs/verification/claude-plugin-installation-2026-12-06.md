# Contributor-reported Claude plugin installation / file integrity

This record was prepared by the publishing contributor, with AI assistance. It is not an independent review or a successful research-task benchmark.

- Read-only verification time (UTC): `2026-12-06T08:09:36.995511+00:00`.
- Claude CLI version: `2.1.163 (Claude Code)`.
- Original upstream instruction commit: `e42723077247538117c5dd5c92c65c65d85ba50a`.
- Plugin: `socialmediascraper-research@socialmediascraper-skills`, version `1.1.0`, local project scope.
- Observed listing: enabled in the original isolated installation project.
- Checked files: all 20 installed/cache SKILL.md files byte-identical to that source snapshot.

The earlier installation on the same date used the official CLI commands below; all three exited 0 and the local plugin listing showed enabled. Those commands fetch the upstream default branch, not a pinned ref. The source commit was recorded separately. The follow-up above ran only `claude --version` and `claude plugin list` in that original isolated project and rechecked the cached file hashes; it did not reinstall or activate a Skill.

```sh
claude plugin marketplace add aistudio12/socialmediascraper-skills --scope local
claude plugin install socialmediascraper-research@socialmediascraper-skills --scope local
claude plugin list
```

Scope matters: listing a local-scope plugin from an unrelated project initially showed disabled there. Repeating the read in the original installation project showed enabled. No enable/disable setting was changed. This record concerns the original project only.

The commands ran with isolated client configuration, provider API/token environment variables removed and nonessential telemetry disabled. No credential, private configuration content, local absolute path or personal data is included here.

**Not tested:** whether a Skill was selected in conversation, its task output, other client runtimes, hosted MCP/OAuth authentication, provider retrieval or any paid API request. Synthetic examples are illustrative, not recorded model results. No compatibility certification or user adoption is inferred.

The later guide revision is documentation-only; its new commit does not change the 20 instruction files checked below. Credentials and paid data remain customer-supplied prerequisites for actual retrieval. Free installation does not include free data or model usage.

| Installed original Skill | SHA-256 of checked SKILL.md |
| --- | --- |
| `facebook-ad-creative-research` | `d2679d31d4c5aebd6cae79c887c26c7114b0d77cac373be787187e1b6a8e087e` |
| `instagram-reels-audit` | `b26183e385e1ab00470c4ded1935ec50b35f05901b2e220718f58f7ef0d39c3d` |
| `linkedin-company-research` | `c40f0d94ebabc31e7b6d0807cdb2893afa977e7aecc0b70b99d760ea66e37513` |
| `pinterest-board-research` | `8f3936e3493bb262a6d89e916a6e7a659542eb9fcdb7ae1a4b19364a4e100298` |
| `reddit-product-feedback` | `d101c7eb58ca865904823e5d53ea158fef3cd2f633abad72c6300afb579f297b` |
| `social-content-change-report` | `33c6a92c1ee1c40215c22a467b68aa42e3af3b5c36773c7dd8e793bb49351e74` |
| `social-media-campaign-report` | `b49d8e3d19262e576d48ab7c3b52e0fd156beffaf6939d76f4291027b8190011` |
| `social-media-comment-research` | `651821d109cd649306bf8bea301ae6c22b1597e97b216f16bee74a72a07525a4` |
| `social-media-competitor-research` | `7298fd82ee27bbf701d70fa0e95cf10c62d76790e6849382e694db5f7f9b62df` |
| `social-media-content-brief` | `49098e40b8c39996519872da07e12d442813a92e285663e7adb4fa744975db74` |
| `social-media-creator-discovery` | `26521fb092042f6eb28c864b52852232f3ad43cf8d2887320bda0c853bb9047e` |
| `social-media-faq-research` | `2a2c8b3f3b5758f22f156b691bf5571fd8e77c364d824dcce2f96a8bb4b9aabd` |
| `social-media-transcript-research` | `12307682291e93f6992a10fd6ecb5f068226b2cad6c419f55dae1be37c5c5200` |
| `socialmediascraper-api` | `a1127b0e1c05321b6cf28864ff05dbd93b33694bf12c6efd274dfcf6037abfeb` |
| `threads-topic-research` | `f8e66c6a2a0043d8e11ab5b93ec1d93e6ea0f6436cc34e25c6753d5bf10995dd` |
| `tiktok-creator-shortlist` | `5e41201942a83be695b81c6ab9c7f74315a830e523e766bf4412023429b96def` |
| `tiktok-shop-product-research` | `9e4265b905a5f29526d61c64abddfff64c2750b3afb3832ee0eec2c6622164aa` |
| `x-brand-conversation-research` | `965c41366de3935f83085343bf8ac71309b820f724ecca48c75aaf88e1619c22` |
| `youtube-sponsor-research` | `b797c0678af9c49ec4d9b37d015fe17325a0d2c0d6d2e48cac4426085694e8cd` |
| `youtube-video-evidence-brief` | `615433038ad5689627acea73a5b538c5a2bc8da167da0287a214a1ca484802d2` |

[Website](https://socialmediascraper.org/) · [Developer setup](https://socialmediascraper.org/docs/) · [Current prices](https://socialmediascraper.org/pricing/)
