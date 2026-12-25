# Potion Belt: website

Official website of **Potion Belt**, a Minecraft Java Edition mod made in Brazil 🇧🇷 by the_steel_soul.

**Live site:** https://joao-pedro-caristeo.github.io/potion-belt-site/
**Download the mod:** https://www.curseforge.com/minecraft/mc-mods/potion-belt

The page shows everything in the mod: items and tiers, the belt and bandolier in 3D on a character (walk, sprint and sneak animations), the potion wheel and HUD, the Advanced Alchemy Bench, recipes, mechanics, every config option and all supported versions.

Languages: English, Português, Español, 简体中文, Deutsch, Français, 日本語. The page picks the browser language; `?lang=pt` (or `en`, `es`, `zh`, `de`, `fr`, `ja`) forces one.

## Files

| File | What it is |
|---|---|
| `index.html` | Page structure |
| `style.css` | Look of the page |
| `app.js` | 3D views, HUD, wheel, tables and language switching |
| `i18n.js` | All text, one block per language |
| `config.js` | Links (CurseForge, Patreon, donation) and mod version |
| `assets/img/` | Mod textures and the vanilla references used by the demos |
| `vendor/three.min.js` | three.js r128 (MIT, see `vendor/three-LICENSE.txt`) |

## Turning on the Donate button

Open `config.js` and paste the link in `donate`:

```js
donate: "https://your-donation-link",
```

The Donate buttons in the header and in the Support section appear as soon as the link is set.

## Editing text

Every sentence lives in `i18n.js`. Change the same key in each language. A key missing in one language falls back to English.

## Running locally

Any static server works, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

---

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft. Minecraft textures © Mojang, shown for reference under the Minecraft Usage Guidelines.

---

## Português

Site oficial do **Potion Belt**, mod de Minecraft Java feito no Brasil por the_steel_soul. Para ligar o botão de doação, coloque o link em `donate` no arquivo `config.js`. Os textos ficam em `i18n.js`, um bloco por idioma.
