# VideoRenderService

**Automated short-form video rendering with ASP.NET Core, Python, FFmpeg, and GitHub Actions.**

VideoRenderService turns product images and structured pricing information into vertical videos, cover images, and publication metadata. It was developed for a practical retail-discount content workflow and is being made more reusable for developers, small teams, and content creators who want to automate repetitive video production.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](VideoRenderService.csproj)
[![Render workflow](https://img.shields.io/badge/GitHub%20Actions-Render%20Video-2088FF)](.github/workflows/render-video.yml)

## Features

- **Single-product videos:** turn a publicly accessible product image into a vertical promotional video, with optional product names and price details.
- **Daily discount lists:** render up to ten structured discount entries into a single video.
- **Customizable duration:** request a video between 3 and 30 seconds.
- **Social video output:** the GitHub Actions pipeline renders 1080 × 1920 vertical videos at 30 fps, with H.264 video and AAC audio in MP4 format.
- **Publication assets:** generate a JPEG cover and JSON manifest containing video and cover URLs, input metadata, a caption, and creation time.
- **Audio selection:** choose a market-specific audio file or a generic fallback, subject to media usage rights.
- **Input validation:** validate image URLs, limit image downloads to 10 MB, restrict redirects, inspect image data, and validate render parameters.
- **Two execution paths:** a workflow-driven renderer and an ASP.NET Core service for standalone image-to-video processing.

## How it works

```mermaid
flowchart LR
    A[Product image or discount data] --> B[Validate input]
    B --> C[Prepare image or list and select audio]
    C --> D[Generate overlay filters]
    D --> E[FFmpeg render]
    E --> F[MP4 video]
    F --> G[JPEG cover]
    F --> H[JSON manifest]
    F --> I[GitHub Pages]
    G --> I
    H --> I
```

The GitHub Actions workflow uses Python to prepare rendering filters and FFmpeg to produce the final media. The ASP.NET Core service provides a separate, simpler image-to-video execution path.

## Quick start: GitHub Actions

1. Fork the repository and enable GitHub Actions.
2. Supply audio assets that you have permission to use in `Assets/Musics/`. See the [audio instructions](Assets/Musics/README.md).
3. Configure GitHub Pages to publish from the `gh-pages` branch, at the root. The workflow publishes generated files to that branch using the repository-provided GitHub token; repository settings must allow this operation.
4. Open **Actions → Render Video → Run workflow**.
5. Fill in the render inputs and start the workflow.
6. Inspect the workflow log and the generated files after the Pages deployment completes.

> GitHub Pages output from a public repository is publicly accessible. Use only media and data intended for publication, and do not include personal data, secrets, or confidential information in render inputs.

### Example: single product

| Workflow input | Example |
| --- | --- |
| `renderMode` | `product` |
| `imageUrl` | A public HTTP(S) URL of an image you are allowed to use |
| `market` | `generic` |
| `durationSeconds` | `10` |
| `requestId` | `demo-product-001` |
| `productName` | `Sample Coffee` |
| `currentPrice` | `79.90 TL` |
| `originalPrice` | `99.90 TL` |
| `discountAmount` | `20.00 TL` |
| `discountPercent` | `20%` |
| `quantity` | `250 g` |

Use a high-resolution image for best results. The legacy `price` input is also supported; `currentPrice` takes precedence. The request ID must contain 1–64 letters, digits, underscores, or hyphens.

### Example: daily discount list

Set `renderMode` to `daily-top-ten`, `market` to `mixed`, and provide a unique request ID, duration, and optionally `listDate`. Paste a JSON array like the following into `topDiscountsJson`:

```json
[
  {
    "productName": "Sample Coffee",
    "market": "generic",
    "currentPrice": "79.90 TL",
    "originalPrice": "99.90 TL",
    "discountAmount": "20.00 TL",
    "discountPercent": "20%"
  }
]
```

Include between one and ten items, with all six fields populated for every item. Input order determines the displayed rank. No `imageUrl` is required for this mode. Example prices are illustrative, not live offers.

### Generated files

The workflow creates these paths, then publishes them to GitHub Pages:

| Output | Relative public URL |
| --- | --- |
| Video | `videos/<requestId>.mp4` |
| Cover | `covers/<requestId>.jpg` |
| Manifest | `manifests/<requestId>.json` |

After deployment, the manifest provides a convenient integration point for systems that need the video URL, cover URL, caption, price information, and render metadata. The service generates assets; it does not directly publish posts to social networks.

## Run the ASP.NET Core service locally

Requirements:

- .NET 10 SDK
- FFmpeg available on the system PATH
- Audio assets with appropriate usage permissions

```bash
git clone https://github.com/miracozal/VideoRenderService.git
cd VideoRenderService
dotnet restore
dotnet run --project VideoRenderService.csproj
```

Use the listening address reported by ASP.NET Core. The service is implemented in C# and writes generated videos under `wwwroot/videos/`. Its rendering features are not identical to the GitHub Actions workflow.

Run the service in a trusted local environment first. For a public deployment, review authentication, rate limits, resource isolation, egress rules, and reverse-proxy configuration. This project is not presented as a hardened multi-tenant hosting service.

## Key project files

| Path | Purpose |
| --- | --- |
| [VideoRenderService.csproj](VideoRenderService.csproj) | ASP.NET Core project targeting .NET 10 |
| [Program.cs](Program.cs) | Service setup and HTTP configuration |
| [Services/VideoRenderer.cs](Services/VideoRenderer.cs) | C# image downloading and video rendering |
| [scripts/download_image.py](scripts/download_image.py) | Image download and validation for the workflow |
| [scripts/prepare_overlay.py](scripts/prepare_overlay.py) | FFmpeg filter and overlay generation |
| [scripts/generate_market_jingles.py](scripts/generate_market_jingles.py) | Generator for original utility music cues |
| [.github/workflows/render-video.yml](.github/workflows/render-video.yml) | Render, cover, manifest, and Pages deployment pipeline |
| [Assets/Musics/](Assets/Musics/) | Audio assets and usage instructions |

## Project status and roadmap

The repository contains a functional rendering implementation originally built for a specific content-generation use case. The following are planned areas of improvement, not claims about features already shipped:

- Separate generic rendering components from application-specific branding and captions.
- Add automated unit and end-to-end rendering tests.
- Improve portability and introduce reproducible Docker deployment.
- Strengthen input validation and operational security.
- Improve error reporting, performance, and documentation.
- Provide reusable integration examples and welcome external contributions.

## Contributing

Feedback, bug reports, documentation improvements, and pull requests are welcome.

- Describe a reproducible issue, including the rendering mode and relevant non-sensitive logs.
- Keep proposed changes narrowly scoped and explain how they were verified.
- Use synthetic or properly licensed sample assets; never include secrets or personal data.
- For significant architectural changes, open an issue to discuss the approach first.

[Open an issue](https://github.com/miracozal/VideoRenderService/issues) · [Browse the source](https://github.com/miracozal/VideoRenderService)

## License and media rights

The original source code and documentation owned by the project author are released under the [MIT License](LICENSE).

Bundled and generated audio, images, rendered media, logos, trademarks, and other third-party materials are not granted a license by the MIT text. See the [audio asset notes](Assets/Musics/README.md) and obtain the necessary rights before using or redistributing media. Market names are used to identify rendering themes and do not imply endorsement or affiliation. Third-party software such as FFmpeg and its codecs is subject to its respective licensing terms.

## Maintainer

Maintained by [Miraç](https://github.com/miracozal), with a focus on practical automation, reusable software, and accessible developer tooling.
