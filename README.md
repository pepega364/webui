# krdpilot WebUI deployments

This repository contains only the built static WebUI and its communication protocol; no firmware images, bootloader code, or main project sources.

- `/universal/` — current WebUI, telemetry v28–v36, application-side pull update with compatible bootloader recovery fallback.
- `/a899314/` — unchanged WebUI from the reference version.

Site: https://pepega364.github.io/webui/

Deployment: Settings → Pages → Build and deployment → Source → GitHub Actions. A push to `main` runs `.github/workflows/pages.yml`.
