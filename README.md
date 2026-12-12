# Vem hjälper? – samhällets hjälpare

Vem hjälper? – samhällets hjälpare is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://vemhjalper.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/vemhjalper

> Det brinner, någon är sjuk, en bok ska lånas. Tryck på den som hjälper – brandkåren, ambulansen, biblioteket. 15 scenarier i tre nivåer, helt utan text att läsa.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Det brinner, någon är sjuk, en bok ska lånas. Tryck på den som hjälper – brandkåren, ambulansen, biblioteket. 15 scenarier i tre nivåer, helt utan text att läsa.

![Vem hjälper? – samhällets hjälpare](public/kort.png)

**Spela:** https://vemhjalper.skolappar.org · **På Skolappar:** [skolappar.org/app/vemhjalper](https://www.skolappar.org/app/vemhjalper) · öppen källkod (MIT)

## Om appen

Ett scenario i taget ritas i kod: eld i ett hus, en säng med en sjuk person, en bokhylla, en trasig cykel, en katt i ett träd. Frågan läses upp och står samtidigt som text, och barnet trycker på en av 2–3 bildkort med samhällets hjälpare: brandkåren, ambulansen, polisen, biblioteket, sopbilen, skolan, vårdcentralen.

Nivå 1 har två bilder och en tydlig situation. Nivå 2 har tre bilder. Nivå 3 har tre yrken som ligger nära varandra, så barnet måste skilja på behovet: polis eller räddningstjänst, skola eller bibliotek, vårdcentral eller bibliotek.

Rätt svar ger en stjärna och en kort förklaring som läses upp (”Brandkåren släcker elden.”). Fel svar kostar ingen stjärna – efter två fel pulserar rätt kort. 15 uppgifter, 15 stjärnor, en slutsida med alla stjärnor.

Allt ritas i kod (SVG), inga bildfiler, ingen inloggning, ingen reklam, inga länkar ut. Rösten är inläst (omni, OmniVoice) och varje replik finns som mp3; med ljudet av står frågan och förklaringen kvar som text.

Tränar Lgr22 Samhällskunskap åk 1–3: centrala samhällsfunktioner, till exempel sjukvård, räddningstjänst och skola – och yrken och verksamheter i närområdet.

## Läroplanen

Vem hjälper? följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 1–3 – Att leva i närområdet:** Centrala samhällsfunktioner, till exempel sjukvård, räddningstjänst och skola. (SH.1-3.2.4)

## Om Skolappar

Vem hjälper? är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Vem hjälper? körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Varför det fungerar på iPad

Allt ritas i kod (SVG), inga bilder att ladda, inget att läsa för att spela: frågan läses upp och
finns samtidigt som text. Tryckytorna är minst 100 px breda. Ingen tidspress, inga liv – fel svar
kostar ingen stjärna och efter två fel pulserar rätt svar.

## Röst

`ljud/lines.js` + `ljud/<hash>.mp3`, röst **omni** (OmniVoice, attribution i appen). Ingen
`speechSynthesis` i koden. Saknad fil = texten visas, appen är tyst.

## Filer

- `public/` – hela appen (index.html, styles.css, app.js, data.js, ljud/, ikoner, kort.png)
- `mp3.py` – genererar röstfilerna från `data.js` (kräver `SHIPHOLM_API_KEY`)
- `gor_ikon.py` – ikoner i appens färg
- `verify.cjs` – `node verify.cjs` (236 kontroller)

Källa för kunskapskravet: Skolverket, Lgr22 (SKOLFS 2010:37), Samhällskunskap åk 1–3.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
