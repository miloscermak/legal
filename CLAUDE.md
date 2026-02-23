# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O projektu

Statická webová stránka – průvodce workshopem „Generativní AI v právní praxi". Cílová skupina: právníci pracující s ChatGPT Enterprise. Stránka je hostovaná na GitHub Pages (`.nojekyll` soubor přítomen).

## Struktura

Celý web je tvořen dvěma soubory:
- `index.html` – kompletní obsah webu včetně inline JavaScriptu (navigace, password overlay, smooth scroll)
- `style.css` – veškeré styly s CSS custom properties, responzivní layout (sidebar + main content)

Žádný build proces, žádné závislosti, žádný bundler. Stačí otevřít `index.html` v prohlížeči.

## Architektura

- **Layout:** fixní sidebar navigace (300px) + scrollovatelný main content. Pod 992px se sidebar skrývá a aktivuje se hamburger menu.
- **Typografie:** fluidní responzivní fonty přes `clamp()` v CSS custom properties (`--fs-xs` až `--fs-4xl`). Fonty: Inter (text) + JetBrains Mono (šablony/kód).
- **Password ochrana:** jednoduchý JS overlay s kontrolou hesla proti hardcoded hodnotě. Autentizace přes `sessionStorage`.
- **Navigace:** scroll-spy pattern – zvýrazňuje aktivní sekci v sidebaru podle scroll pozice.

## Deployment

GitHub Pages z větve `claude/workshop-website-01QpVFT7CnJeT28FcESR2Lgi`. Remote: `https://github.com/miloscermak/legal.git`.

## Konvence

- Veškerý obsah je v češtině (jazyk stránky `lang="cs"`)
- CSS používá BEM-like třídy a custom properties definované v `:root`
- Responzivní breakpointy: 1400px, 1200px, 992px, 600px
- Print styly skrývají sidebar a password overlay
