<p align="center">
  <img src="assets/banner.jpg" alt="Dolmenwood IT — unofficial Italian translation for Foundry VTT" width="100%">
</p>

# Dolmenwood IT — Italian translation of the system (free package)

[🇮🇹 Italiano](README.md) · **🇬🇧 English**

**Unofficial** Italian translation of the **Dolmenwood** game system for
**Foundry VTT** — the **free package only**:

- interface and character sheets (`lang` strings)
- free compendia: classes, kindreds, player maps
- Quickstart (*The Weaver & the Redcaps*)

> **Foundry VTT is required.** This repository is **not a standalone program**: it is
> additional content for Foundry Virtual Tabletop. Without a licensed copy of
> Foundry VTT installed on your computer it cannot be used.

**Not included**: the rulebooks or the `dolmenwood-premiumgame` module.

**Status**: BETA — translation complete, playtesting in progress.

---

## 1. What you need (before you start)

Prepare these four things, in order:

| # | Item | Where to get it | Notes |
|---|---|---|---|
| 1 | **Foundry VTT version 14** | official website foundryvtt.com (paid) | Tested on 14.371. **Required.** |
| 2 | **Dolmenwood system 2.7.1** | inside Foundry: *Game Systems → Install System* | The free system by Necrotic Gnome |
| 3 | **Babele module 2.9.1** (with **lib-wrapper**) | inside Foundry: *Add-on Modules → Install Module* | Needed for compendia translation |
| 4 | **This repository** | GitHub: green **Code → Download ZIP** button | Contains the translation |

### What Babele is for (plainly explained)

Foundry handles two different things:

- **interface and sheets** (buttons, labels, sheets): translated by the
  **`dolmenwood-it`** module (files in the `lang/` folder);
- **compendium content** (classes, kindreds, maps, Quickstart): translated by
  **Babele**, which shows the Italian text *without modifying* the original system data.

So:

- without Babele: you get the Italian interface, but compendia stay in English;
- with Babele and the module: everything is in Italian.

Babele also requires **lib-wrapper** (dependency): if not already installed, install it
from the same modules panel.

---

## 2. Step-by-step installation

### Step 0 — Close Foundry

Close Foundry VTT before copying files. You will reopen it at the end.

### Step 1 — Find the Foundry «Data» folder

This is the folder where Foundry keeps worlds, systems and modules (not the application
folder). To find it: start Foundry, then in the setup screen press **Browse Data Folder**.

Typical paths (if you did not change anything):

| System | Path of the «Data» folder |
|---|---|
| Windows | `C:\Users\<user>\AppData\Local\FoundryVTT\Data` |
| macOS | `~/Library/Application Support/FoundryVTT/Data` |
| Linux | `~/.local/share/FoundryVTT/Data` |

From now on we simply call it **`Data`**.

### Step 2 — Download this repository

1. Open the GitHub page of this repository.
2. Press the green **Code** button → **Download ZIP**.
3. Unzip it: you get a folder containing `module.json`, `lang/`, `translations/`,
   `mappings.json`, `README.md`…

### Step 3 — Copy the module (interface, sheets, free compendia)

Inside `Data`, create the folder:

```text
Data/modules/dolmenwood-it/
```

Put **`module.json`** and the **`lang/`** folder (with its 4 files) in it. Result:

```text
Data/
└── modules/
    └── dolmenwood-it/
        ├── module.json
        └── lang/
            ├── it.json
            ├── it-traits.json
            ├── it-classes.json
            └── it-kindreds.json
```

⚠️ `module.json` must sit **directly** inside `Data/modules/dolmenwood-it/`.
If it is one folder deeper (e.g. `dolmenwood-it-main/dolmenwood-it/`), move it up: this
is the most common reason why «the module does not show up in Foundry».

### Step 4 — Copy the translation files for Babele

Inside `Data`, create the folder:

```text
Data/traduzioni-dolmenwood-it/
```

Inside it, create the **`it/`** folder. Then copy:

- `mappings.json` → `Data/traduzioni-dolmenwood-it/mappings.json`
- the three files from `translations/it/` → `Data/traduzioni-dolmenwood-it/it/`

Result:

```text
Data/
└── traduzioni-dolmenwood-it/
    ├── mappings.json
    └── it/
        ├── dolmenwood.classes.json
        ├── dolmenwood.kindreds.json
        └── dolmenwood.maps.json
```

⚠️ `it` is lowercase; `mappings.json` sits in the parent folder (not inside `it/`).

### Step 5 — Install system and modules in Foundry

Reopen Foundry (do not launch the world yet) and, in the setup screen:

1. **Dolmenwood system**: *Game Systems* → *Install System* → search
   **Dolmenwood** and install it (version 2.7.1).
2. **Babele and lib-wrapper**: *Add-on Modules* → *Install Module* → search
   **Babele** and install it; repeat for **lib-wrapper** if it was not installed
   automatically.
3. **Create the world** (if you have none): *Worlds* → *Create World* → title of your
   choice, system **Dolmenwood**.
4. **Launch the world** and open **Manage Modules**: tick
   **Babele**, **lib-wrapper** and **Dolmenwood IT** (*Traduzione Italiana Dolmenwood*).
   Press **Save**.

### Step 6 — Select the Italian language

In the world: gear icon **Configure Settings** → **Core** → **Language** → **Italiano**,
then save. If Foundry asks to reload, reload the page (F5).

### Step 7 — Point Babele to the translation folder

Still in **Configure Settings** → **Module Settings** → **Babele** →
**Translation Files Directory**: type exactly

```text
traduzioni-dolmenwood-it
```

Save and reload the world (F5). This tells Babele to read `Data/traduzioni-dolmenwood-it/`.

### Step 8 — Check that it works

Open the Dolmenwood system compendia in the sidebar: **Classes**, **Kindreds**, **Maps**
(including the **Quickstart**). Names and text should appear in Italian; the interface
and buttons will be in Italian too.

---

## 3. Troubleshooting

| Symptom | What to check |
|---|---|
| Module does not appear in *Manage Modules* | `module.json` must be at `Data/modules/dolmenwood-it/module.json` (not in an extra subfolder) |
| Compendia still in English | Babele enabled; language *Italiano*; `Data/traduzioni-dolmenwood-it/` contains `mappings.json` and `it/*.json`; Babele setting `traduzioni-dolmenwood-it` saved and world reloaded |
| Interface still in English | **Dolmenwood IT** module enabled in *Manage Modules* and language *Italiano* |
| Foundry reports incompatibility | Foundry **14** and Dolmenwood system **2.7.1** are required (or versions declared in `module.json`) |
| Babele error | **lib-wrapper** missing or Babele is not 2.9.x |

---

## 4. Updating the translation

Download the ZIP again and repeat steps 3 and 4, overwriting the files. No data in your
world is touched.

---

## 5. Repository contents

| Path | What it translates |
|---|---|
| `module.json` | module manifest for Foundry |
| `lang/it.json` | interface and messages |
| `lang/it-traits.json` | traits |
| `lang/it-classes.json` | classes |
| `lang/it-kindreds.json` | kindreds |
| `translations/it/dolmenwood.classes.json` | classes compendium |
| `translations/it/dolmenwood.kindreds.json` | kindreds compendium |
| `translations/it/dolmenwood.maps.json` | maps compendium + Quickstart |
| `mappings.json` | how Babele links compendium fields to translations |

---

## Typos, reports and contributing

**Every typo is welcome**: the translation is in BETA and improves thanks to its users.
Reporting an error or suggesting a correction is useful and requires no technical skills or
special tools. You only need a free GitHub account (if you do not have one: on github.com
press **Sign up** and create one). You may write in English or in Italian.

### Reporting an error or typo (without touching files)

1. Open the repository page: <https://github.com/grindinote/dolmenwood-it>
2. Click the **Issues** tab at the top, then the green **New issue** button.
3. In the **title**, write briefly what you found (e.g. «Typo in Classes compendium: Bard»).
4. In the **body**, state as precisely as you can:
   - where you saw it (which compendium, sheet or message);
   - the wrong text, copied and pasted if possible;
   - the correct text it should be;
   - a screenshot, if you like (drag it into the issue text box).
5. Click **Submit new issue**. Done: the report is public and the maintainer fixes it.

### Proposing a fix directly (pull request, from the browser too)

If you prefer to fix the text yourself, you can do it right on the GitHub website, without
installing anything:

1. Find the file to change using this table:

   | What you want to fix | File |
   |---|---|
   | interface, messages, sheets | `lang/it.json` |
   | traits | `lang/it-traits.json` |
   | classes (interface file) | `lang/it-classes.json` |
   | kindreds (interface file) | `lang/it-kindreds.json` |
   | classes compendium | `translations/it/dolmenwood.classes.json` |
   | kindreds compendium | `translations/it/dolmenwood.kindreds.json` |
   | maps compendium and Quickstart | `translations/it/dolmenwood.maps.json` |

2. Open the file on GitHub and click the **pencil** icon (*Edit this file*).
3. Change **only the text to be fixed**, leaving keys, quotes, commas, braces and
   numbers/dice untouched. The files are JSON: if you break the structure (an extra comma,
   a missing comma, an unclosed quote) the module will not load. If unsure, use the issue
   route above instead.
4. Click **Propose changes** (green button). GitHub asks you to create a copy of the
   repository (**fork**): accept, it is automatic and free.
5. Fill in the **Description** box (what you fixed and why), then click **Create pull
   request**.
6. Your proposal is reviewed and, if accepted, merged into the translation.

In short: **reports are always welcome**, whether it is a one-letter typo or a sentence
that needs rephrasing. A question about a game term is a useful report too.

### Can't do it on your own? Ask an AI assistant

If installing or fixing seems complicated, you can ask an AI assistant (for example
ChatGPT, Claude or Gemini) to guide you: it is allowed and needs no prior experience.
Copy and paste one of the texts below, filling in what is in brackets.

**For installation** (state your system: Windows, macOS or Linux):

> I am installing the Foundry VTT module «dolmenwood-it» on my computer (Windows/macOS/Linux).
> Read the instructions in this README (paste them below) and guide me step by step:
> tell me where to find the Data folder, which folders to create and what to copy where,
> and ask me if any step is unclear. Do not give me commands that require me to reply.

**For fixing a typo**:

> This is the JSON file from the repository github.com/grindinote/dolmenwood-it (paste the
> file content or the relevant portion here). In the text «(wrong text)» there is an error:
> it should read «(correct text)». Tell me exactly how to edit the file keeping the JSON
> valid, and check that commas and quotes are right.

**For drafting a report**:

> Help me write a GitHub issue in English: I found this error in the dolmenwood-it module
> for Foundry VTT: (describe where, the wrong text and the correct one). Give me a ready-to-
> paste title and body.

Two warnings:

- **never paste personal data** (passwords, emails, keys, card numbers): they are not needed
  for this;
- an AI can make mistakes: **always check** its answers against the instructions in this
  README, and if it tells you to delete or change files not mentioned here, stop and do
  not do it.

## Credits

Dolmenwood © Necrotic Gnome (<https://necroticgnome.com/>).
Original texts, system and trademarks belong to Necrotic Gnome.

This is a community translation, **not affiliated with nor endorsed by** Necrotic Gnome.
No content from the paid module is included.

## License

No license: this repository grants no rights over Necrotic Gnome's texts or trademarks.
The translation work is provided as-is, for personal and community use.
