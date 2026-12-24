# ✨ Elglass Internal Translate

**Guild Wars 2 in Brazilian Portuguese — right while you are playing.**

Elglass Internal Translate is a translation addon for Guild Wars 2 that follows
the player: dialogue, quest objectives, items, the whole interface, cutscene
subtitles and names show up in Portuguese **without closing and reopening
windows** and **without reloading the screen**.

Made by **DracanX** · © 2026 DracanX — all rights reserved.

🌐 **English** (this page) · **[Português (Brasil)](./README_pt-br.md)**

---

## 🎮 What it does for you

| | Feature | In a few words |
|---|---|---|
| 💬 | **Dialogue and conversations** | NPC speech, choices and interaction text show up in Portuguese. |
| 🧭 | **Quests, renown hearts and objectives** | The text in your story journal and on screen is translated. |
| 🎬 | **Cutscene subtitles** | The subtitle is translated along with the speech. |
| 🖥️ | **The game interface** | Menus, buttons, options, warnings and labels. |
| 🎒 | **Items, weapons, armor, dyes, maps, achievements…** | Every name and description you see on screen. |
| 👤 | **Names the game knows** | NPCs, creatures, skills, regions, waypoints, points of interest. |
| ⚡ | **Live translation** | As soon as a translation arrives, the text **already on screen updates by itself** — no clicks needed. |
| 🧠 | **A memory that learns** | Anything translated once is shown in Portuguese right away, forever. The more you play, the more complete and instant the addon gets. |
| 🌐 | **Community translation** | A shared translation pack the addon downloads by itself (once a day, only what changed). |
| 🈯 | **A glossary done right** | Game terms translated correctly (party invites, salvage menu, rarity tiers…), not word-for-word. |
| 🎛️ | **You choose what to translate** | Categories you can switch on and off one by one: weapons, armor, achievements, maps, dyes… and even the whole interface. |
| 🔒 | **Privacy first** | Everything happens on your computer, inside the game. Nothing is sent anywhere. |

---

## 🧩 How it works (no hassle)

1. **It listens to the game.** Whenever the game prepares text to show — a line, an item, a button — the addon notices.
2. **Already known?** If that translation is already in your memory, it is delivered on the spot.
3. **Not known?** It asks the **translator** (which works in the background, without freezing the game) and stores the answer.
4. **Done!** When the translation is ready, the addon asks the game itself to redraw that text. The window you had open flips to Portuguese, on its own.
5. **It learned.** The translation is kept. Next time, that text comes out in Portuguese as fast as step one.

---

## 🚀 Every feature in detail

### ⚡ Live text
The most requested feature: dialogue, quest objectives, the interface and
cutscene subtitles are updated **as soon as the translation arrives**, without
closing and reopening the window and without replaying the scene. It is an
experimental option and ships switched off — turn on **“Live text
(experimental)”** in the addon window to use it.

### 🧠 A memory that learns
Every translation delivered is stored on your computer. Repeated texts (the
same item, the same line, the same menu label) start showing up in Portuguese
instantly — even when the automatic translator is off.

### 🎛️ You choose what to translate
Every **name and title** belongs to a category, and every category has its own
checkbox in the addon window. The main ones:

- **Interface:** UI (menus, buttons, options, warnings)
- **Gear and items:** Weapons, Armor, Consumables, Containers, Trophies, Trinkets, Back items, Bags, Keys, Relics, Tools, Gizmos, Crafting materials, Upgrade components, Mini pets, Gathering tools, Jade modules, Power cores
- **Progress:** Achievements, Titles, Masteries, Expansions and Living World
- **World:** Maps, Regions, Sectors, Points of interest, Waypoints, Vistas
- **Character:** Skills, Traits, Specializations, Races, Professions, Pets (ranger)
- **Combat:** Boons, Conditions, Effects
- **Looks and extras:** Dyes, Outfits, Mount skins, Finishers, Novelties, Coins and badges, Guild upgrades, WvW skills
- **NPC names**

Switching a checkbox off leaves **only that group of names** in English — the
text of descriptions and dialogue stays in Portuguese. Hover over a checkbox:
it shows the original category name and explains what belongs there.

### 🈯 Glossary at hand
The automatic translator does not know the game's universe. The glossary fixes
that before anything else: `Party Invite` becomes **“Convite para grupo”**, not
“Convidar para festa”; the salvage menu and the rarity tiers (`Fine` →
**Incomum**, `Masterwork` → **Obra-prima**, `Rare` → **Raro**…) come from it
too.

It is a plain file, `glossario.tsv`, in the addon folder: one line per term,
with the English text and the translation separated by a tab. The file starts
with instructions on how to edit it. Add, remove or fix terms whenever you
like — it is the first source consulted and has the final say over everything.

### 🌐 Community translation
Besides your personal memory, the addon uses a pack of translations shared with
the community. It comes **switched on out of the box**: in the addon window the
box **“Baixar traduções do repositório”** is already ticked — the addon checks
once a day, downloads only what changed and keeps it. If you would rather not
use it, just untick it. You can also prefer the community translation over your
own local memory, and **roll back to the previous version** with one click if
an update does not please you.

### 🤝 Contributing (ticked by default, and only on your computer)
The box **“Colaborar com a tradução da comunidade”** is also ticked by default:
the addon collects, in a file on your computer, the translations you have and
the community does not yet. **Nothing is sent over the internet** — you decide
what to do with the file. Untick it if you do not want to contribute.

### 🔄 Fresh catalogs
The game gets new content all the time. The addon can refresh its knowledge of
items, names and maps by itself (every 7 days by default), and you can force it
whenever you want with the **“Atualizar agora”** button.

### 🪟 The addon window
On the addon's page in Nexus you see, at a glance:

- the **state** of the translator (running, stopped…), the memory and text capture;
- **three counters**: unique texts found, translations received and how many times
  the translated text has already appeared on screen;
- the **display** checkboxes — **Mostrar texto traduzido**, **Pausar traduções**,
  **Texto em tempo real** and **Varrer a memória do jogo**;
- the **Names and titles** checkboxes, by category;
- the **Community translation**, **Catalogs** and **Translator** cards, with buttons
  such as **Iniciar / Parar / Reiniciar**, **Testar tradução**, **Abrir pasta**,
  **Atualizar agora**, **Verificar agora** and **Voltar à tradução anterior**.

The addon also registers a Nexus shortcut — **Mostrar texto traduzido** — that
you can bind to a key and use to switch the on-screen translation on and off
instantly.

---

## 🔒 Privacy

- Everything runs **on your computer**. The addon has no server and does not
  send your data anywhere.
- The translator is a program you have installed yourself (the `ptbr` folder
  ships with the package). The addon only talks to it.
- The community translation comes switched on out of the box; untick **“Baixar
  traduções do repositório”** and the addon will not touch the network for it.
- Contributing is also ticked by default and, even so, the addon only writes a
  file on your computer.

---

## 📦 How to install

1. Have **Nexus** installed (the Guild Wars 2 addon manager).
2. Download the latest version from **Releases**.
3. Copy the contents into the game's `addons` folder, keeping the folder next
   to the addon file:

   - `elglass_internal_translate.dll`
   - `elglass_internal_translate/` (catalogs, the updater and the pt-BR translator)

4. Open the game and enable **Elglass Internal Translate** in the Nexus addon list.
5. Open the addon page (Configure): the translator should show up as *Running*.
   Click **Testar tradução** to confirm everything is working.

Done. Log in and play normally — the more you play, the more complete the addon
gets.

---

## ❓ Frequently asked questions

**Will the game feel heavier?**
No. Text capture is light. The only heavy option is **“Varrer a memória do
jogo”**, which ships switched off and exists only in case you want to look for
texts the game does not hand over by itself.

**Is the translation slow the first time?**
A little: the addon does not know anything yet. Every new text is sent to the
translator and stored. From then on it is instant.

**Is there a term translated wrongly?**
Add the term to `glossario.tsv` in the addon folder (one line: English, tab,
translation) and it takes effect the next time the addon loads. The glossary
takes priority over everything else.

**Can I use another translator?**
Yes. Every subfolder of the addon's `tradutor/` folder is a translator, and its
`tradutor.toml` file says the name shown in the list and the program to run
(`name` and `command`). The file starts with instructions. Copy the folder under
a new name, point `command` to your program and reopen the addon page.

**Do I need the internet to use it?**
No. Memory and translator work offline. Only the community translation and the
catalog refresh use the internet — both come switched on out of the box and can
be switched off in the addon window.

**Is anything of mine sent out?**
No. See the **Privacy** section above.

**I want the interface in English, but the rest in Portuguese.**
Untick the **UI (interface do jogo)** checkbox in the addon window.

**I want to see the original text of an item.**
Untick its category (for example **Armas**) or press the **Mostrar texto
traduzido** shortcut, which toggles the display on the spot.

---

## 📝 Credits, license and notices

**Elglass Internal Translate** was created and is maintained by **DracanX**.
© 2026 DracanX — all rights reserved.

**License:** free for any **noncommercial** use — you may use, copy and redistribute
the addon (including GitHub forks and mirrors), as long as this license and the
notices travel with every copy and nothing is charged. Commercial use, modifying the
binaries and reverse engineering are prohibited. The source code is not licensed.
Full text: [LICENSE](LICENSE) (English) · [LICENSE.pt-BR](LICENSE.pt-BR) (Portuguese).
Based on the PolyForm Noncommercial License 1.0.0.

This project is not affiliated with ArenaNet, NCSOFT or Nexus/Raidcore.GG.
Guild Wars 2 is a trademark of its respective owners.

If the addon helps you enjoy the game more, consider supporting development —
it is the support icon inside the addon window. 💚
