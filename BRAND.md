# Mincovna — Brand Guidelines

> Vizuální a verbální identita projektu Mincovna. Tento dokument je referencí pro autora a případné contributory, aby brand zůstal konzistentní napříč repem, dokumentací, případnou webovkou a sociálními sítěmi.

---

## 📋 Obsah

1. [Identita](#identita)
2. [Etymologie & Story](#etymologie--story)
3. [Vizuální systém](#vizuální-systém)
4. [Voice & Tone](#voice--tone)
5. [Aplikace](#aplikace)
6. [Ne-použít](#ne-použít)

---

## Identita

### Jméno
**Mincovna** *(česky)* — *The Mint* *(anglicky, fallback)*

### Vyslovení
[`min-tsov-na`] · česky standardně

### Bilingual lockup
```
MINCOVNA
— The Mint —
```

### Tagline (primární)
> *Tady se razí pravé peníze.*

### Tagline (anglický fallback)
> *Real money. Real time. Real custody.*

### Pozicování v jedné větě
> Mincovna je self-hosted místo, kde tvůj Bitcoin stack žije, počítá se a dává smysl — bez cloudu, bez lock-inu, s českými daněmi out of the box.

---

## Etymologie & Story

**Mincovna** je v češtině místo, kde se razí mince. Historicky to byly budovy, kde se ze surového stříbra a zlata stávaly **pravé peníze** — drobné, hmatatelné nositele hodnoty, kterým se dalo věřit.

V moderním světě, kde *fiat* peníze jsou už jen čísla v cloudu cizích bank, je **Bitcoin návratem ke konceptu pravých peněz**. Mincovna jako aplikace je místo, kde **tvoje peníze (sats) žijí pod tvým klíčem**, počítají se ti, a nikdo jiný k nim přístup nemá.

To je celá filozofie v jednom slově: **Mincovna — tady jsou tvé pravé peníze.**

### Proč ne "Mint" anglicky

Pro *Czech-first* projekt s lokální BTC komunitou je české jméno feature, ne bug. *"The Mint"* funguje jako anglický fallback v mezinárodních kontextech (GitHub README, OSS komunita), ale primární je česká forma.

V crypto světě navíc *"mint"* mainstreamově znamená **NFT minting** — což my neděláme. Česká *Mincovna* tu konotaci elegantně obchází.

---

## Vizuální systém

### Vizuální směr: **Sovereign / Hard Money**

Klasický, vážný, archaický. Inspirace: starožitné mincovny, klasická typografie, knihovna z 18. století. Žádné gradient buttons, žádné neonové barvy, žádný "Web3 hype" feel.

### Paleta

```
--paper   #F8F2E5   warmer cream, primary background
--cream   #F0E7D2   secondary surface
--gold    #B89968   accent (subdued, classy gold)
--orange  #E8821C   active state, Bitcoin nod (use sparingly)
--rust    #8C2F0D   editorial accent, links, errors
--ink     #1A1814   primary text, never pure black
```

**Rules of thumb:**
- 80% paper + ink (čisté)
- 15% gold accents (highlights, lines)
- 5% rust nebo orange (jen pro důraz, klíčové akce)

### Typografie

**Display / headlines:**
[**Fraunces**](https://fonts.google.com/specimen/Fraunces) (variable serif)
- 300 weight pro velké hero texty
- 400-500 wordmark / brand
- Italic pro editorial accents

**Body / UI:**
[**EB Garamond**](https://fonts.google.com/specimen/EB+Garamond)
- 400 default
- 500-600 emphasis

**Monospace / numbers:**
[**JetBrains Mono**](https://fonts.google.com/specimen/JetBrains+Mono)
- Pro všechna čísla v tabulkách (tabular nums!)
- Pro hash-y, addresy, kód

**Pairing logic:**
- Headlines vždy Fraunces
- UI prose Garamond
- Numbers vždy mono (tabular alignment)
- Nikdy nepoužívat sans-serif (Inter, system fonts) — narušilo by to klasický feel

### Wordmark

Primární wordmark je **MINCOVNA** v Fraunces 400, all caps, letter-spacing `0.18em`. Klasický Trajan-feel.

```
M I N C O V N A
```

**Varianty:**
- **A · Trajan caps** — primary, pro hero / coverpages
- **B · Italic editorial** *(Mincovna)* — pro editorial / content
- **C · Bilingual lockup** — *MINCOVNA — The Mint —* pro mezinárodní kontexty
- **D · Tagline lockup** — wordmark + ornament + tagline pod
- **E · Monogram seal** — kruhová pečeť s "M" pro app icon, favicon, social avatar

Detailní typografické varianty jsou v `BRAND_EXPLORATION.html` (artifact z brand brainstormu).

### App icon / Favicon

Kruhová pečeť (seal/coin) s velkým **M** v Fraunces 300. Barevné varianty:
- Light: gold M na cream pozadí
- Dark: gold M na ink pozadí
- iOS app icon: ink M na cream pozadí (iOS preferuje světlé pozadí)

### Ornamenty

Pro rozdělovače, dekorace:
- `⁂` (asterism) — center break
- Klasické fleurony (Unicode `❦` `❧`) sparingly
- Tenké zlaté linky (`1px solid var(--gold)` s opacity 30%)

---

## Voice & Tone

### Principy

**1. Show, don't preach.**
Žádné *"revolutionary AI-powered crypto experience"*. Jen čísla a co znamenají. Mincovna nedává rady, ukazuje stav.

**2. Czech-first, English-ready.**
UI primárně česky. Tech termíny (xpub, UTXO, FIFO) anglicky bez překladu. Veškerý texty i18n-ready od začátku.

**3. Žádný moonboy slang.**
Místo *"pump"*, *"moon"*, *"diamond hands"* — věcný jazyk: *realizovaný zisk*, *doba držení*, *průměrná nákupní cena*. BTC kultura, ne reddit kultura.

**4. Privacy-respektující copy.**
*"Tvoje klíče zůstávají u tebe."* — to není marketing claim, ale product principle. Copy reflektuje co kód reálně dělá.

**5. Stručnost > rozvláčnost.**
Krátké věty. Jeden concept na odstavec. Když řeč zpomalí, klíč je v důrazu, ne v délce.

### Tonové kontrasty

| Místo | Tón | Příklad |
|---|---|---|
| README headline | Vážný, sebejistý | *"Self-hosted nástroj..."* |
| In-app empty states | Suchý humor OK | *"Nic tu zatím není. Připoj svůj xpub."* |
| Error messages | Direct, bez omluv | *"Nepodařilo se připojit ke Coinmate. Zkontroluj API klíč."* |
| Daňové sekce | Formální, faktický | *"Tato pozice se osvobodí od daně dne 15.3.2027."* |
| Brand storytelling | Klasický, archaický | *"Tady se razí pravé peníze."* |
| Bezpečnostní upozornění | Vážný, naléhavý bez paniky | *"Nikdy nepřidávej API klíč s `withdraw` permission."* |

### Slovník

**Používáme:**
- *peníze*, *hodnota*, *zůstatek*
- *self-custody*, *cold storage*
- *držba*, *doba držby*, *realizovaný zisk*
- *cenový spike*, *propad* (ale ne *pump* / *dump*)
- *DCA* (akronym OK, vysvětlený v glosáři)
- *HODL* sparingly (jen kde je to BTC-kulturně přesné)

**Nepoužíváme:**
- *crypto* (raději *Bitcoin* nebo *kryptoměna*)
- *moon*, *to the moon*, *🚀*
- *diamond hands*, *paper hands*
- *fud*, *fomo* jako mainline copy (občas v glosáři OK)
- *bro*, *anon*, *gm*, *wagmi*
- *AI-powered* (i kdybychom někdy AI použili)

---

## Aplikace

### GitHub repo
- **Org / repo name:** `mincovna`
- **Description:** *"Self-hosted Bitcoin portfolio tracker s českými daněmi. Postaveno pro lidi, kteří berou self-custody vážně."*
- **Topics:** `bitcoin`, `self-hosted`, `czech`, `portfolio-tracker`, `trezor`, `coinmate`, `tax`, `agpl`

### README hero
```markdown
# Mincovna

> Self-hosted místo, kde tvůj BTC stack žije a dává smysl.
> Bez cloudu. Bez lock-inu. S českými daněmi.

🚧 Pre-MVP · Building in public
```

### Sociální profile (až později)

- **X / Twitter:** `@mincovna_app` (nebo `@mincovna_btc`)
- **Bluesky:** `mincovna.bsky.social`
- **Mastodon:** vlastní self-hosted instance? Nebo `@mincovna@mstdn.social`

**Bio template:**
> *Self-hosted BTC tracker s českými daněmi. Tady se razí pravé peníze. 🇨🇿 · AGPL-3.0*

### Avatary
- Profile pic: monogram seal (M v kruhu, gold on ink)
- Banner: wordmark MINCOVNA na cream pozadí, ornament fleurony

---

## Ne-použít

Brand je definovaný stejně tím, co **není**:

❌ **Crypto šedo-zlaté gradienty** — Mincovna je flat, classical, ne futuristic
❌ **Stock photos lidí s notebooky** — visual identity je typografická a abstraktní
❌ **Bitcoin logo přímo v marketingu** — odkazujeme na *koncept* hard money, ne na trademark Bitcoin Foundation
❌ **Emojis v nadpisech / wordmark** — text-only severity (občas v body OK)
❌ **Sci-fi monospace fonts** (Orbitron, Audiowide) — Mincovna je klasická, ne futuristická
❌ **Neonové akcenty / glow efekty** — ne. Vše má být tišené, jako kniha.
❌ **Anglické "We"-marketing** — píšeme *já*, ne *we are excited to announce*
❌ **Stock crypto čekřty s green/red candles** — pokud zobrazujeme grafy, jsou v naší paletě (rust pro pokles, gold pro růst, ne klasické tradingview red/green)

---

## Příklady do/don't

### ✅ Do
> *Mincovna sleduje tvůj BTC stack. Lokálně, šifrovaně, s českými daněmi.*

### ❌ Don't
> *🚀 Mincovna is the next-gen AI-powered Bitcoin portfolio tracker that revolutionizes how you HODL!*

---

### ✅ Do *(error message)*
> *Nepovedlo se načíst zůstatky z Coinmate. Zkontroluj API klíč v nastavení.*

### ❌ Don't
> *Oops! Something went wrong 😅 Don't worry, our team is on it!*

---

### ✅ Do *(notification)*
> *BTC dnes spadlo na 1 850 000 Kč. Tvůj alert byl nastaven na 1 900 000 Kč.*

### ❌ Don't
> *🔥 BTC just dipped! Time to BUY! 💎🙌*

---

## Asset folder

Doporučená struktura:

```
brand/
├── README.md
├── logo/
│   ├── wordmark-light.svg
│   ├── wordmark-dark.svg
│   ├── monogram-light.svg
│   └── monogram-dark.svg
├── icons/
│   ├── favicon.ico
│   ├── apple-touch-icon.png
│   └── android-chrome-{192,512}.png
├── fonts/
│   └── (offline copy fontů pro self-host, viz licence GFonts)
└── colors.json
```

---

## Licence brandu

Brand assets (logo, wordmark, ikony) jsou publikovány pod **CC BY 4.0**. Můžeš je používat v komentářích, recenzích, fork-ech projektu — pokud uvedeš autora a neoznačíš svůj derivát jako oficiální *Mincovna*.

Slovo **"Mincovna"** jako název projektu je v této fázi *unregistered* — pokud někdy projekt poroste a bude registrován jako TM, podmínky se aktualizují.

---

*This brand document is itself open source. Suggestions welcome via PR.*
