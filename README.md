# Mincovna

> Self-hosted, open-source nástroj pro sledování bitcoinového portfolia. Postaveno pro lidi, kterým záleží na soukromí, self-custody, a českých daních.

> **Status:** 🚧 Pre-MVP. Building in public, ale zatím to dělám hlavně pro sebe.

---

## Co to je

Mincovna je tvoje osobní místo, **kde se počítá kolik máš pravých peněz**. Ne v cloudu, ne na cizím serveru — u tebe doma.

- 📊 **Portfolio dashboard** — kolik máš, jakou to má hodnotu, jak se to vyvíjelo
- 🔐 **Read-only by default** — žádné API klíče, které by mohly hýbat tvými coiny
- 🇨🇿 **České daně out of the box** — FIFO, 3-letý časový test, 100k limit
- 🏠 **Self-hosted** — Docker Compose na laptopu nebo Raspberry Pi
- 🌐 **Multi-device přes Tailscale** *(volitelné, později)* — telefon + laptop, ale nic na internetu

## Filosofie

Bitcoin jsou **pravé peníze**. Tvůj tracker by měl být taky pravý — žádný cloud, žádné lock-in, žádné placené plány.

Mincovna je **mincovna**: místo, kde tvé peníze žijí, jsou počítány a dávají smysl. Nikdo jiný k nim nemá klíč.

## Pro koho

- ✅ Máš Trezor (nebo jiný HW wallet s xpub)
- ✅ Používáš Coinmate
- ✅ Bereš bezpečnost vážně
- ✅ Žiješ v ČR a řešíš daňové přiznání
- ❌ Nehledáš trading bota ani signální platformu
- ❌ Nechceš multi-CEX trading dashboard

## Tech stack

- **Backend:** Python 3.12 · FastAPI · PostgreSQL · SQLAlchemy
- **Frontend:** Next.js 14 · Tailwind · shadcn/ui · TradingView Lightweight Charts
- **Deployment:** Docker Compose · Tailscale (Fáze 2)

Detail v [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Quick start

> ⚠️ Pre-MVP. Tohle pravděpodobně ještě nefunguje. Konkrétní příkazy doplním po dokončení Phase 0.

```bash
git clone https://github.com/<user>/mincovna.git
cd mincovna
cp .env.example .env
# upravit .env (master key, DB password)
docker compose up
```

Pak otevřeš `http://localhost:3000` v Chrome a v menu klikneš *"Install Mincovna…"* — vypadá to jako desktop app.

## Roadmapa

| Fáze | Co | Stav |
|---|---|---|
| 0 | Setup & scaffolding | 🔄 |
| 1 | Tracker MVP (Trezor xpub + Coinmate read-only) | ⏳ |
| 2 | P&L + cost basis (FIFO) | ⏳ |
| 3 | České daně | ⏳ |
| 4 | Cenové alerty + manuální triggery | ⏳ |
| 5 | PWA + multi-device přes Tailscale | ⏳ |

Plný breakdown v [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Bezpečnost

Stručně: read-only by default, encrypted secrets, žádný `withdraw` permission na Coinmate API klíči, žádné public exposure (Tailscale-only přístup ve Fázi 2). Detailní threat model v `ARCHITECTURE.md`.

**Found a security issue?** Napiš mi na [TODO: kontakt]. Prosím netrhej hlavu publicky.

## License

[AGPL-3.0](./LICENSE) — můžeš to fork-ovat, používat, modifikovat. Pokud to provozuješ jako network service pro ostatní, tvoje úpravy musí být open source.

## Co tomu říká autor

Tohle je **můj osobní projekt**. Stavím to primárně pro sebe — protože existující trackery mi nesedí (cloud, platí, US daně). Pokud se to bude hodit i tobě, super. Pokud ne, taky super. Pull requesty a feedback vítám, ale netvrď že to je firma — není.

---

*Real money. Real time. Real custody.*

🇨🇿 Postaveno v Brně.
