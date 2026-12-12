# Marre & Marta

Marre & Marta is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://marre-marta.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/marre-marta

> Plocka undan i rätt ordning, håll dig undan för fröknarna och samla ihop till julklappar – tomten ringer när nissarna byggt klart!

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

Plocka undan i rätt ordning, håll dig undan för fröknarna och samla ihop till julklappar – tomten ringer när nissarna byggt klart!

![Marre & Marta](public/kort.png)

**Spela:** https://marre-marta.skolappar.org · **På Skolappar:** [skolappar.org/app/marre-marta](https://www.skolappar.org/app/marre-marta) · öppen källkod (MIT)

## Om appen

Marre vill helst leka, men fröken Marta vill att allt ska ligga på sin plats – annars ringer hon föräldrarna. Dra med tummen över spelplanen (spaken dyker upp där du sätter tummen) eller tryck dit du vill gå, så plockar Marre undan. Sakerna ska tas i den ordning receptet visar: då ringer tomten och berättar att nissarna bygger en julklapp av det du samlat. Tre nivåer med en, två och tre fröknar. Kuddhörnorna gör dig osynlig en stund.

Passar barn 4–8 år, iPad eller mobil. Inget att installera, inga köp, ingen inloggning.

Koppling till Lgr22: Matematik, Förskola till åk 3 – ”Entydiga stegvisa instruktioner och hur de konstrueras, beskrivs och följs som grund för programmering.” Receptets ordning tränar just det: att följa en instruktion steg för steg.

## Läroplanen

Marre & Marta följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Algebra:** Entydiga stegvisa instruktioner och hur de konstrueras, beskrivs och följs som grund för programmering. Hur symboler används vid stegvisa instruktioner. (MA.1-3.2.4)
- **Matematik, åk 1–3 – Problemlösning:** Strategier för att lösa matematiska problem i elevnära situationer. (MA.1-3.6.1)

## Om Skolappar

Marre & Marta är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Marre & Marta körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Så hänger filerna ihop

* `public/app.js` – spelplan 13×9 rutor i canvas, fröknarnas rundor med BFS,
  städtakt (oredamätaren), recept och julklappar, WebAudio-ljud och svensk
  talsyntes. Styrning: flytande tumspak (dyker upp där tummen sätts), tryck-dit-gå
  via BFS, och piltangenter på tangentbord.
* `public/styles.css` – HUD, receptrad, kontroller, samtal- och klarrutor. Allt
  ryms på iPad i landskap utan sidscroll.
* `public/index.html` – SEO, Open Graph, JSON-LD och startskärm (genereras av
  `skolappar-port/start_screen.py`).
* `public/` i övrigt – ikoner (ritade av `bygg_ikoner.py`), Fredoka-typsnitt,
  manifest, robots, sitemap, `kort.png` (1200×900 till katalogen) och `og.png`.
* `Dockerfile` + `deploy/nginx.conf` – statisk sajt: `public/` kopieras rakt in i
  nginx. **index.html måste ligga i `public/`** – kopierar man bara `public/`
  in i `/usr/share/nginx/html` utan att `index.html` följer med blir det kvar
  nginx egen välkomstsida.

## Utveckla lokalt

```bash
cd public && python3 -m http.server 8420   # allt serveras från public/ direkt
```

## Publicera

```bash
git add -A && git commit -m "..." && git push
python3 ../skolappar-port/rebuild_until.py marre-marta   # väntar på built_sha == HEAD
```

Tack till Magnus Froste. Gratis, ingen inloggning, ingen reklam, inga
tredjepartsanrop – ingen data lämnar webbläsaren.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
