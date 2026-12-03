# ARCHITECT

Map the architecture of your mind. A 30-question self-reflection tool that draws on ten established psychology frameworks (Big Five, attachment theory, Schwartz values, defense mechanisms, Jungian shadow and more) and places you in one of 24 archetypes. Available in English and Greek.

Live site: https://architect-personality-test.netlify.app

Designed and built by Maria Mouratidou.

## Privacy by design

- All scoring runs in the browser. Answers are never sent to a server.
- Progress is kept only in the visitor's own browser (local storage) and can be erased from the Privacy panel.
- Fonts and libraries (D3, qrcode-generator) are self-hosted. The page contacts no third-party services.
- `netlify.toml` sets a strict Content Security Policy, `no-referrer`, and other security headers.

## What it is, and is not

ARCHITECT is a tool for self-reflection. It has not been clinically validated and is not a diagnosis, a clinical assessment or a substitute for professional advice.

## Structure

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `fonts/`: self-hosted Exo 2, Inter and JetBrains Mono (SIL Open Font License)
- `vendor/`: D3 v7.8.5 (ISC) and qrcode-generator 1.4.4 (MIT)
- `og.png`, `favicon.svg`, `apple-touch-icon.png`: sharing image and icons
- `netlify.toml`: hosting configuration and security headers

## Deploying

The site is static. Netlify publishes the repository root with no build step; every push to `main` goes live.
