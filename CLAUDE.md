# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O projektu

Statická webová stránka – praktický průvodce pro právníky, kteří chtějí používat AI nástroje (ChatGPT, Claude, Gemini, Copilot) v advokátní praxi. Veřejně přístupný web, hostovaný na GitHub Pages (`.nojekyll` soubor přítomen).

## Struktura

Celý web je tvořen dvěma soubory:
- `index.html` – kompletní obsah webu včetně inline JavaScriptu (navigace, smooth scroll, scroll-spy)
- `style.css` – veškeré styly s CSS custom properties, responzivní layout (sidebar + main content)

Žádný build proces, žádné závislosti, žádný bundler. Stačí otevřít `index.html` v prohlížeči.

## Architektura

- **Layout:** fixní sidebar navigace (300px) + scrollovatelný main content. Pod 992px se sidebar skrývá a aktivuje se hamburger menu.
- **Typografie:** fluidní responzivní fonty přes `clamp()` v CSS custom properties (`--fs-xs` až `--fs-4xl`). Fonty: Inter (text) + JetBrains Mono (šablony/kód).
- **Navigace:** scroll-spy pattern – zvýrazňuje aktivní sekci v sidebaru podle scroll pozice.
- **Obsah:** 13 sekcí – od úvodu přes přehled AI nástrojů, bezpečnost, anatomii zadání, praktické šablony (klauzule, revize, spory, rešerše, účetní závěrka, interní dokumenty) až po závěrečný checklist.

## Deployment

GitHub Pages. Remote: `https://github.com/miloscermak/legal.git`.

## Konvence

- Veškerý obsah je v češtině (jazyk stránky `lang="cs"`)
- CSS používá BEM-like třídy a custom properties definované v `:root`
- Responzivní breakpointy: 1400px, 1200px, 992px, 600px
- Texty psány konverzačním stylem podle STYLE.md autora (Miloš Čermák) – webový režim
