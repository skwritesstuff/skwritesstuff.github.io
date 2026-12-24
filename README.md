# AI tools by Seamus Kelleher

The hub page for three free, browser-based AI tools.

**Live:** https://tools.seamus.online/

![Hub preview](assets/og-preview.png)

| Tool | What it covers | Source |
| --- | --- | --- |
| [Enterprise AI Consumption Forecaster](https://skwritesstuff.github.io/enterprise-ai-consumption-forecaster/) | Annual commit drawdowns, usage spikes, model routing/caching and mid-term restructures for enterprise AI deals. | [enterprise-ai-consumption-forecaster](https://github.com/skwritesstuff/enterprise-ai-consumption-forecaster) |
| [Token Pruning & Latency Simulator](https://skwritesstuff.github.io/token-pruning-sandbox/) | Multimodal video-AI latency, VRAM and FP16/INT8/FP4 quantization trade-offs. Not live GPU benchmarks. | [token-pruning-sandbox](https://github.com/skwritesstuff/token-pruning-sandbox) |
| [School or Work](https://skwritesstuff.github.io/school-or-work/) | Browser-only decision matrix and opportunity-cost calculator comparing graduate programs against enterprise AI roles. | [school-or-work](https://github.com/skwritesstuff/school-or-work) |

## Files

| File | Role |
| --- | --- |
| `index.html` | The whole page |
| `assets/site.css` | Evergreen brand colors, type and layout |
| `assets/fonts/` | Poppins, IBM Plex Sans and Epilogue, bundled under the SIL Open Font License |
| `assets/lockup.svg`, `assets/favicon.svg`, `assets/apple-touch-icon.png` | seamus.online logo and icons, from the brand kit |
| `assets/waves.svg` | The brand's three Evergreen waves |
| `assets/art/` | Each tool's social image, used on its card |
| `assets/og-preview.png` | 1200×630 social preview |
| `CNAME` | Records the custom domain |
| `.github/workflows/pages.yml` | Deploys the repository root to GitHub Pages |

There is no build step. To preview locally:

```sh
python3 -m http.server 8000
```

## Deployment

Every push to `main` deploys through GitHub Actions. The workflow can also be run by hand from the Actions tab.

The custom domain is set under **Settings → Pages**. With an Actions deployment, GitHub ignores the `CNAME` file, so change the setting if the domain changes. DNS needs one record: `CNAME`, host `tools`, value `skwritesstuff.github.io`.

Because this is the account's user site, its custom domain also applies to project sites: `skwritesstuff.github.io/<repo>/` redirects to `tools.seamus.online/<repo>/`.

[seamus.online](https://seamus.online)
