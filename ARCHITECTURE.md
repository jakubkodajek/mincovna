# Mincovna — Architecture & Design Doc

> Technický design document pro Mincovnu — self-hosted Bitcoin portfolio tracker.

> **Status**: design doc · Pre-MVP · 2026-Q2

---

## 📋 Obsah

1. [Vize & filosofie](#vize--filosofie)
2. [Pro koho je to (a pro koho ne)](#pro-koho-je-to-a-pro-koho-ne)
3. [Co Mincovna dělá / nedělá](#co-mincovna-dělá--nedělá)
4. [Tech stack](#tech-stack)
5. [Architektura](#architektura)
6. [Bezpečnostní model](#bezpečnostní-model)
7. [Data zdroje](#data-zdroje)
8. [České daňové specifika](#české-daňové-specifika)
9. [Roadmapa](#roadmapa)
10. [Open source approach](#open-source-approach)
11. [Quick start](#quick-start)
12. [Migrace Fáze 1 → Fáze 2](#migrace-fáze-1--fáze-2)
13. [Glosář](#glosář)

---

## Vize & filosofie

### Proč Mincovna existuje

Existující portfolio trackery (CoinTracker, Koinly, Delta, atd.) mají dva systematické problémy z pohledu českého bitcoinera:

1. **Cloud-first**: tvoje data + API klíče sedí na *jejich* serverech. Pokud nevěříš jim, nevěříš tomu trackeru.
2. **US/EU-tax-first**: česká specifika (3-letý časový test, 100k Kč limit, FIFO metoda) buď chybí nebo jsou polovičaté.

Mincovna je **opak**: data zůstávají u tebe, daně počítá podle českého režimu, a Bitcoin bere jako prioritní asset.

### Pět principů

1. **Self-custody first** — tvoje klíče zůstávají na tvém Trezoru. Aplikace nevyžaduje nic, co by mohlo pohnout coiny.
2. **Privacy by design** — žádný cloud, žádné telemetrie, žádné analytics, žádné účty.
3. **Sovereign data** — vše běží lokálně nebo na tvém home serveru. Žádné externí dependence pro core funkce.
4. **Czech-first** — UI a daňová logika optimalizována pro české uživatele, ale i18n-ready.
5. **Bitcoin > altcoin** — prioritně BTC. Multi-coin je vedlejší produkt, ne core hodnota.

---

## Pro koho je to (a pro koho ne)

### ✅ Pro tebe, pokud…

- Máš Trezor (nebo jiný HW wallet s xpub)
- Používáš Coinmate (nebo plánuješ)
- Chceš mít *přehled* o portfoliu, ne *radu* od cloud appky
- Bereš bezpečnost vážně
- Žiješ v ČR a řešíš daňové přiznání
- Nejsi alergický na pár hodin setupu

### ❌ Není pro tebe, pokud…

- Hledáš trading bota nebo signální platformu
- Chceš multi-CEX trading dashboard (Binance, Kraken, Bybit)
- Nechceš se starat o self-hosting
- Hledáš mobile-first nativní app
- Chceš accounting software pro firmu

---

## Co Mincovna dělá / nedělá

### ✅ Dělá

- **Portfolio overview** — celková hodnota v CZK/USD/BTC, historický graf
- **On-chain sledování** — z xpub Trezoru
- **CEX sledování** — Coinmate read-only API
- **Cost basis tracking** — FIFO lot accounting per asset
- **Realizovaný / nerealizovaný P&L**
- **České daně** — 3-letý časový test, 100k limit, FIFO výpočet
- **Cenové alerty** — push notifikace na cenu/portfolio
- **Manuální triggery** — UI pro zadávání limit/stop orderů na Coinmate
- **Sync mezi zařízeními** (Fáze 2) — PWA na telefon + desktop

### ❌ Nedělá (non-goals)

- **Trading bot** — žádná automatizovaná logika ("kup, když RSI < 30")
- **Algoritmická TA** — bez backtesteru, bez strategy engine
- **Tax filing** — počítáme čísla, ale daně podáváš ty
- **Multi-user / SaaS** — single-user self-hosted
- **Custodial features** — nikdy neuložíme tvůj seed
- **Withdraw automation** — i když by Coinmate API umožnilo, jdeme cestou minimálních permissions
- **Altcoin focus** — multi-coin podporujeme, ale BTC je prvotřídní

---

## Tech stack

### Backend

| Vrstva | Technologie | Proč |
|---|---|---|
| Runtime | Python 3.12 | Maturita, knihovny, lokální vývoj snadný |
| Framework | FastAPI | Async, Pydantic v2, OpenAPI z krabice |
| ORM | SQLAlchemy 2.0 + Alembic | De-facto standard, migrations |
| Validation | Pydantic v2 | Same as FastAPI native |
| Scheduler | APScheduler | Pro periodické sync joby |
| HTTP client | httpx | Async friendly |
| Crypto | cryptography (Fernet) | Šifrování secrets v DB |

### Frontend

| Vrstva | Technologie | Proč |
|---|---|---|
| Framework | Next.js 14 (App Router) | RSC, dobré SEO, PWA-ready |
| Styling | Tailwind CSS | Rychlý vývoj, mobile-first |
| Components | shadcn/ui | Copy-paste, plně customizable |
| Charts | TradingView Lightweight Charts | Profi-vypadající candle/line grafy |
| Other charts | Recharts | Pro portfolio breakdowns |
| Data fetching | TanStack Query | Cache, optimistic updates |
| Typography | Fraunces + EB Garamond + JetBrains Mono | Sovereign brand direction (viz BRAND.md) |

### Storage

| Vrstva | Technologie | Proč |
|---|---|---|
| RDBMS | PostgreSQL 16 | Maturita, JSON support, pgcrypto |
| Cache | Redis 7 (volitelné) | Rate-limit cache, queue |

### Infrastructure

| Vrstva | Technologie | Proč |
|---|---|---|
| Containerization | Docker + Compose | One-command deploy |
| VPN (Fáze 2) | Tailscale | Free, WireGuard-based, CGNAT friendly |
| OS (server, Fáze 2) | Ubuntu Server 24.04 LTS / Debian 12 | Stabilita |

---

## Architektura

### Fáze 1: Desktop-only (lokální web app)

```
┌─────────────────────────────────────────────────┐
│  TVŮJ LAPTOP / DESKTOP                          │
│                                                 │
│  $ docker compose up                            │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐            │
│  │  Next.js     │  │  FastAPI     │            │
│  │  :3000       │◄─┤  :8000       │            │
│  └──────────────┘  └──────┬───────┘            │
│         ▲                 │                     │
│         │                 ▼                     │
│         │          ┌──────────────┐            │
│         │          │ PostgreSQL   │            │
│         │          │ :5432        │            │
│         │          └──────────────┘            │
│         │                                       │
│  ┌──────┴───────┐                              │
│  │ Chrome /     │                              │
│  │ "Install     │                              │
│  │  as App"     │  → desktop app feeling      │
│  └──────────────┘                              │
└─────────────────────────────────────────────────┘
                  │
                  │ outbound HTTPS
                  ▼
   ┌──────────────────────────────────┐
   │  External APIs                   │
   │  - BlockBook (Trezor xpub)       │
   │  - Coinmate API (read-only)      │
   │  - CoinGecko (price data)        │
   └──────────────────────────────────┘
```

**Charakteristiky:**

- Běží jen když máš PC zapnuté
- Žádný server, žádné VPN, žádná veřejná IP
- Data v lokálním Postgres v Docker volume
- "Install as App" v Chrome → vypadá jako desktop app
- Žádné měsíční náklady

### Fáze 2: Home server + multi-device

```
┌─────────────────────────────────────────────────────────┐
│  HOME SERVER (Raspberry Pi 5 / Mini PC / starý NB)     │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  Next.js     │  │  FastAPI     │  │ PostgreSQL   │ │
│  │  (PWA)       │◄─┤              │◄─┤              │ │
│  └──────────────┘  └──────┬───────┘  └──────────────┘ │
│                            │                            │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Tailscale daemon                                 │  │
│  └──────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────┘
                           │
                ┌──────────┴──────────┐ Tailscale VPN
                │                     │ (žádné public expose)
       ┌────────▼─────────┐  ┌────────▼──────────┐
       │  Telefon         │  │  Notebook         │
       │  - Tailscale app │  │  - Tailscale app  │
       │  - Web app       │  │  - Browser        │
       │    "Add to       │  │                   │
       │     Home Screen" │  │                   │
       └──────────────────┘  └───────────────────┘
                  ▲                      ▲
                  └──────────┬───────────┘
                             │
                             │ Push notifications
                             │ (Web Push API)
                             ▼
                  Apple APNs / Google FCM
```

**Charakteristiky:**

- Server běží 24/7
- Telefon i notebook se připojují přes Tailscale
- **Nic není vystavené do internetu**
- Přístup odkudkoliv (cestování, kavárna, dovolená)
- "Sync" mezi zařízeními = jeden zdroj pravdy na serveru
- PWA na telefonu vypadá jako nativní app
- Push notifikace na cenové alerty

### Klíčový princip: stejný kód v obou fázích

Migrace z Fáze 1 do Fáze 2 = zkopírovat `docker-compose.yml` + `.env` na server, nainstalovat Tailscale. **Žádný refactor.**

---

## Bezpečnostní model

### Princip 1: Read-only by default

Všechny integrace začínají read-only:
- **Trezor xpub** — *nelze* z xpub poslat coiny. Maximum risk = privacy leak.
- **Coinmate API** — `view info` + `view history` permissions only. Žádný `trade`, žádný `withdraw`.

### Princip 2: API permissions tiered (pokud uživatel chce trading)

Když uživatel **chce** zadávat ordery z aplikace:
- Vytvoří **druhý** Coinmate API klíč s `trade` permission
- Tento klíč má **IP whitelist** (jen home IP)
- **Nikdy** `withdraw` permission
- Uživatel je výslovně varován o riziku

### Princip 3: Encrypted at rest

- Master encryption key v environment variable (`.env`, mimo git)
- API klíče šifrovány Fernet symmetric encryption v DB
- Database backups šifrovány age/GPG

### Princip 4: Network isolation

**Fáze 1**: aplikace běží jen na `localhost`. Žádný binding na 0.0.0.0.

**Fáze 2**: aplikace dostupná **pouze přes Tailscale tailnet IP**. Žádné port forwarding, žádné public IP, žádné HTTPS cert pro internet. Tailscale poskytuje:
- WireGuard šifrování end-to-end
- Identity-based access (jen tvá zařízení)
- Magic DNS (`mincovna.tailnet.ts.net`)
- Funguje za CGNAT

### Princip 5: Sweep to self-custody (volitelné, doporučené)

Periodicky doporučujeme uživateli sweepnout zůstatek z Coinmate na vlastní Trezor (manuálně nebo s asistencí UI). Pravidlo: **na Coinmate jen tolik, kolik potřebuješ aktuálně k tradingu**, větší zůstatky do cold storage.

### Threat model — co chráníme proti

| Hrozba | Mitigace |
|---|---|
| Únik API klíče (DB compromise) | Fernet šifrování + master key v env + IP whitelist |
| Útok na home server zvenku | Tailscale = nic nevystaveno |
| Phishing / malware na uživatelově PC | Žádný withdraw permission = nelze poslat coiny |
| Coinmate kompromitace | Sweep strategie = většina zůstatku v self-custody |
| Hardware krach domácího serveru | Pravidelné DB backupy mimo |

### Threat model — co NEchráníme

- Fyzický útok na uživatele (rubber-hose) — to je jiná diskuze
- Útok na samotný Trezor (firmware exploit) — Trezorův threat model
- Útok na Coinmate (custodial risk) — limit expozice přes sweep

---

## Data zdroje

### Bitcoin on-chain (Trezor xpub)

**Primární**: BlockBook od SatoshiLabs
- `https://btc1.trezor.io` (mainnet)
- `https://eth1.trezor.io` (Ethereum, pokud podporujeme)
- API: `/api/v2/xpub/{xpub}?details=transactions`
- Free, rate-limited, nativně podporuje xpub

**Fallback**: Mempool.space API
- Pro případ že BlockBook je dolů
- Stejné endpointy přibližně

**Pokročilé**: Vlastní Bitcoin Core node + Electrs
- Pro maximum sovereignty
- Vyžaduje ~700 GB disk, dlouhý sync
- Volitelné, ne defaultní

### Coinmate API

- Endpoint: `https://coinmate.io/api`
- Auth: API key + secret + nonce (HMAC-SHA256)
- Read-only: `/balances`, `/transactionHistory`, `/orderHistory`
- Trading (volitelné): `/buyLimit`, `/sellLimit`, `/buyInstant`, `/sellInstant`
- Rate limit: ~10 requests/sec

### Cenová data

**Primární**: CoinGecko Free API
- Free tier: 10–30 calls/min
- Historical OHLC daily up to 365 days
- Pro daňové výpočty potřebujeme historic CZK ceny → CoinGecko `/coins/{id}/history?date=DD-MM-YYYY`

**Fallback**: Coinmate ticker
- `/api/ticker?currencyPair=BTC_CZK`
- Real-time ale jen pro páry obchodované na Coinmate

---

## České daňové specifika

> ⚠️ **Disclaimer**: Tahle sekce je informativní. Mincovna počítá čísla, ale daně podává uživatel. Pro certified advice konzultuj daňového poradce.

### Aktuální režim (od 2025)

- **3-letý časový test**: pokud držíš krypto déle než 3 roky, prodej je **osvobozen** od daně z příjmu
- **100 000 Kč/rok limit**: souhrnný roční obrat z prodeje krypta do 100k Kč je **osvobozen**, bez ohledu na držbu
- **Nad limit**: 15–23 % daň z příjmu (závisí na celkovém příjmu)
- **FIFO metoda**: prodej se mečuje s nejstaršími nákupy

### Co Mincovna spočítá

- Pro každou transakci: holding period, FIFO match na konkrétní lots
- Roční report: realizovaný zisk/ztráta, kolik podléhá dani, kolik je osvobozeno
- "Holding period alerts": *"Tvoje pozice z 15. 3. 2023 bude za 124 dní osvobozená — zvaž odkládání prodeje"*
- CSV export pro daňové přiznání

### Co Mincovna NEspočítá

- DPH (krypto-krypto směny v ČR jsou od DPH osvobozeny, ale konkrétní situace se liší)
- Daňová optimalizace přes s.r.o. / podnikání
- Mining income (zdaňuje se jinak)

---

## Roadmapa

### Phase 0: Setup (víkend)
- [ ] Repo init, AGPL v3 licence
- [ ] Docker Compose setup (Postgres + FastAPI + Next.js)
- [ ] CI/CD basics (GitHub Actions: lint, type-check, test)
- [ ] README + tato architektura
- [ ] BRAND.md

### Phase 1: Tracker MVP (měsíc 1)
- [ ] Trezor xpub integration (BlockBook)
- [ ] Coinmate API (read-only)
- [ ] Settings UI: přidat xpub, přidat API klíč
- [ ] Šifrování secrets v DB
- [ ] Základní portfolio overview (CZK + BTC)
- [ ] Sync job (každých 15 min)

### Phase 2: P&L + cost basis (měsíc 2)
- [ ] Lot-based accounting model
- [ ] FIFO matching engine
- [ ] Realizovaný/nerealizovaný P&L
- [ ] Historický graf hodnoty portfolia
- [ ] CoinGecko integration pro historic prices

### Phase 3: Daňový tracking (měsíc 3)
- [ ] 3-year hold tracker
- [ ] 100k limit warnings
- [ ] Roční CSV report
- [ ] "Days until tax-free" indicator per lot

### Phase 4: Manual triggers + alerts (měsíc 4)
- [ ] Cenové alerty UI
- [ ] Web Push API setup
- [ ] Manuální zadávání Coinmate limit/stop orderů z UI
- [ ] Email backup notifikace

### Phase 5: Multi-device + PWA (měsíc 5–6)
- [ ] PWA manifest + service worker
- [ ] Mobile-responsive polish (bottom nav, touch targets)
- [ ] Offline cache pro read-only views
- [ ] Add-to-home-screen flow
- [ ] Setup home server documentation
- [ ] Tailscale setup guide

### Phase 6+: Optional (až Phase 5 funguje)
- [ ] Multi-asset (ETH, ostatní altcoiny)
- [ ] Lightning Network sledování
- [ ] Multiple xpub / multiple Coinmate accounts
- [ ] Backup/restore flows
- [ ] Webhook integrations (Discord, Telegram alerts)

### Co schválně NEděláme zatím
- Trading bot / strategy engine
- Backtester
- Multi-user
- SaaS / cloud verze

---

## Open source approach

### Licence: **AGPL v3**

**Proč ne MIT/Apache:**
Pokud by někdo vzal kód a hostoval to jako SaaS (Coinbase-style), MIT by mu to dovolil bez open-source jeho úprav. AGPL to vyžaduje.

**Proč ne BSL/SSPL:**
Není to OSI-approved open source. Komunita to nepřijme tak dobře.

**AGPL říká:** kdo provozuje tenhle kód jako network service, musí publikovat svůj zdroj. Self-hosting pro vlastní potřebu = bez závazků. Použití pro vnitřní firemní účely = bez závazků.

Toto je standard pro projekty jako Mastodon, Bitwarden Server, Nextcloud, Plausible Analytics.

### Příspěvky

```
CONTRIBUTING.md (až bude potřeba)
├── Code of conduct
├── How to set up dev environment
├── How to run tests
├── PR process
├── Czech-friendly: PR popis OK i v češtině
└── DCO sign-off (Developer Certificate of Origin)
```

### Komunita

**Primární:**
- GitHub Issues + Discussions
- Možná Matrix room pro chat (over Telegram, kvůli censorship resistance)

**Sekundární:**
- Štosuj.cz komunita
- BTC TheBlocks (Brno)
- Trezor community Discord

---

## Quick start

> ⚠️ TODO: po dokončení Phase 0 doplnit konkrétní příkazy.

```bash
# Klonování
git clone https://github.com/<user>/mincovna.git
cd mincovna

# Setup environment
cp .env.example .env
# Otevři .env a nastav:
#   - MASTER_KEY (generuj přes `openssl rand -base64 32`)
#   - POSTGRES_PASSWORD (random)
#   - JWT_SECRET (random)

# Build & run
docker compose up -d

# Check status
docker compose ps
docker compose logs -f

# Open in browser
open http://localhost:3000
```

První spuštění:
1. Vytvoř lokální admin účet (jen pro tebe)
2. Settings → Add xpub: vlož BTC xpub z Trezoru
3. Settings → Add Coinmate API: vlož read-only API klíč
4. Počkej ~1–2 min na první sync
5. Dashboard ti ukáže portfolio

---

## Migrace Fáze 1 → Fáze 2

Když nastane den, kdy chceš multi-device sync:

```bash
# 1. Hardware setup
# Pi 5, mini PC, nebo starý notebook s Ubuntu Server 24.04

# 2. Na serveru
git clone https://github.com/<user>/mincovna.git
cd mincovna
cp .env.example .env
# Stejné secrets jako lokálně, NEBO nově generované

# 3. Migrace dat (pokud chceš zachovat lokální)
# Na laptopu:
docker compose exec postgres pg_dump -U postgres app > backup.sql
scp backup.sql user@homeserver:~/

# Na serveru:
docker compose up -d postgres
docker compose exec -T postgres psql -U postgres app < backup.sql

# 4. Spustit vše
docker compose up -d

# 5. Tailscale
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
# Note tailnet IP, e.g. 100.x.x.x

# 6. Na laptopu, telefonu: instaluj Tailscale app, login do stejného tailnetu

# 7. Test
# V telefon browser: http://[tailnet-IP]:3000
# Add to Home Screen
```

Done. Cca 30–60 min práce.

---

## Glosář

| Termín | Význam |
|---|---|
| **xpub** | Extended public key — z Trezoru. Umožňuje read-only sledování všech adres pod ním. Z xpub *nelze* nic odeslat. |
| **UTXO** | Unspent Transaction Output — Bitcoin "mince". Tvůj zůstatek je suma UTXOs na tvých adresách. |
| **DCA** | Dollar-Cost Averaging — strategie pravidelného nákupu (např. 1000 Kč týdně). |
| **HODL** | "Hold On for Dear Life" — neprodávat dlouhodobě. BTC mem. |
| **Stack sats** | Akumulovat satoshi (= 1/100 000 000 BTC). BTC kulturní jazyk. |
| **Lot** | Konkrétní nákupní transakce s cenou + datem. Pro FIFO accounting. |
| **FIFO** | First In, First Out — při prodeji se mečuje proti nejstaršímu lotu. Standard pro české daně. |
| **Self-custody** | Ty držíš svoje klíče (Trezor). Opak = custodial (Coinmate, Coinbase). |
| **Cold storage** | Klíče offline, neexponované online attack vector. Synonym Trezor / hardware wallet. |
| **Mempool** | "Nezapsané" transakce čekající na block. Indikuje network congestion. |
| **Sat / Satoshi** | 1/100 000 000 BTC. Nejmenší jednotka. |
| **Cost basis** | Nákupní cena assetu. Pro výpočet zisku/ztráty při prodeji. |
| **PWA** | Progressive Web App — web app instalovatelná na desktop/mobil. |
| **Tailscale** | Free VPN nadstavba nad WireGuard. Pro tento projekt: bezpečný přístup k home serveru. |

---

**License:** GNU Affero General Public License v3.0 (AGPL-3.0)

**Status:** Pre-MVP design phase. Vítáme review, feedback, a pull requesty na vylepšení této specifikace.

---

*Postaveno pro českou bitcoinovou komunitu. Real money, real time, real custody.*
