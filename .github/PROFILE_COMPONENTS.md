# Profile components

The profile is rendered directly by GitHub from the root `README.md`.

| Component | Upstream | Configuration |
| --- | --- | --- |
| Header and footer | [Capsule Render](https://github.com/kyechan99/capsule-render) | Query parameters in the README image URLs |
| Typing animation | [Readme Typing SVG](https://github.com/DenverCoder1/readme-typing-svg) | `lines`, `font`, `color`, `duration`, and `pause` |
| Repository cards and statistics | [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats) | `username=ThisIsCosine`, public repository data |
| Contribution streak | [GitHub Streak](https://github.com/DenverCoder1/github-readme-streak-stats) | `user=ThisIsCosine` |
| Recent contribution chart | [Activity Graph](https://github.com/Ashutosh00710/github-readme-activity-graph) | Current Cloudflare Workers endpoint |
| Contribution snake | [Platane/snk](https://github.com/Platane/snk) | `.github/workflows/profile-widgets.yml` |
| Topic badges | [Shields.io](https://shields.io) | Badge text and colors in the README |

## Contribution snake

The committed light and dark SVGs were generated with `generate-snake-animation@3.5.0`, using the real calendar from <https://github.com/users/ThisIsCosine/contributions> on 2026-11-30. The local generation adapter supplied the public dates, contribution counts, and activity levels to the upstream renderer. It did not create synthetic activity.

After publication, `profile-widgets.yml` runs the upstream `Platane/snk/svg-only@v3` Action. It refreshes both assets daily, when the README or workflow is pushed to `main`/`master`, or when started manually from the Actions tab. It uses the repository's built-in `GITHUB_TOKEN`; no personal access token is needed. It commits only the two generated snake SVGs.

The other components use their providers' hosted SVG endpoints. All account-dependent URLs target `ThisIsCosine`.
