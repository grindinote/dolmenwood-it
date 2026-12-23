# Dolmenwood IT — traduzione italiana del sistema (pacchetto gratuito)

**🇮🇹 Italiano** · [🇬🇧 English](README.en.md)

Traduzione **non ufficiale** in italiano del sistema di gioco **Dolmenwood** per
**Foundry VTT** — solo il **pacchetto gratuito**:

- interfaccia e schede (stringhe `lang`)
- compendi gratuiti: classi, stirpi, mappe del giocatore
- Avvio Rapido (*The Weaver & the Redcaps*)

> **Serve Foundry VTT.** Questo repository **non è un programma autonomo**: è un
> contenuto aggiuntivo per Foundry Virtual Tabletop. Senza una copia di Foundry VTT
> (a pagamento, con licenza) installata sul tuo computer non si può usare.

**Non include** i manuali né il modulo `dolmenwood-premiumgame`.

**Stato**: BETA — traduzione completa, collaudo in corso.

---

## 1. Che cosa ti serve (prima di cominciare)

Prepara questi quattro pezzi, nell'ordine:

| # | Cosa | Dove si prende | Note |
|---|---|---|---|
| 1 | **Foundry VTT versione 14** | sito ufficiale foundryvtt.com (a pagamento) | Verificato con 14.371. **Obbligatorio.** |
| 2 | **Sistema Dolmenwood 2.7.1** | dentro Foundry: *Gioco → Installa sistemi* | È il sistema gratuito di Necrotic Gnome |
| 3 | **Modulo Babele 2.9.1** (con **lib-wrapper**) | dentro Foundry: *Moduli → Installa modulo* | Serve per tradurre i compendi |
| 4 | **Questo repository** | GitHub: pulsante verde **Code → Download ZIP** | Contiene la traduzione |

### A cosa serve Babele (spiegato semplice)

Foundry distingue due cose:

- **l'interfaccia e le schede** (pulsanti, etichette, finte): le traduce il modulo
  **`dolmenwood-it`** (i file nella cartella `lang/`);
- **il contenuto dei compendi** (classi, stirpi, mappe, Avvio Rapido): lo traduce
  **Babele**, che mostra i testi italiani *senza modificare* i dati originali del sistema.

Quindi:

- senza Babele: avrai l'interfaccia in italiano, ma i compendi resteranno in inglese;
- con Babele e il modulo: tutto in italiano.

Babele richiede anche **lib-wrapper** (dipendenza): se non è già installato, installalo
dallo stesso pannello dei moduli.

---

## 2. Installazione passo per passo

### Passo 0 — Chiudi Foundry

Chiudi Foundry VTT prima di copiare i file. Lo riaprirai alla fine.

### Passo 1 — Trova la cartella «Dati» di Foundry

È la cartella dove Foundry tiene mondo, sistemi e moduli (non è la cartella
dell'applicazione). Per trovarla: avvia Foundry, nella schermata di configurazione
premi **Sfoglia cartella dati** (*Browse Data Folder*).

Percorsi tipici (se non hai cambiato nulla):

| Sistema | Percorso della cartella «Dati» |
|---|---|
| Windows | `C:\Users\<utente>\AppData\Local\FoundryVTT\Data` |
| macOS | `~/Library/Application Support/FoundryVTT/Data` |
| Linux | `~/.local/share/FoundryVTT/Data` |

D'ora in poi chiamiamo questa cartella semplicemente **`Data`**.

### Passo 2 — Scarica questo repository

1. Apri la pagina GitHub del repository.
2. Premi il pulsante verde **Code** → **Download ZIP**.
3. Scompatta lo ZIP: ottieni una cartella con dentro `module.json`, `lang/`,
   `translations/`, `mappings.json`, `README.md`…

### Passo 3 — Copia il modulo (interfaccia, schede, compendi gratuiti)

Dentro `Data`, crea la cartella:

```text
Data/modules/dolmenwood-it/
```

Ci devono finire **`module.json`** e la cartella **`lang/`** (con i suoi 4 file).
Risultato:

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

⚠️ `module.json` deve stare **direttamente** dentro `Data/modules/dolmenwood-it/`.
Se lo trovi due cartelle più in basso (per esempio `dolmenwood-it-main/dolmenwood-it/`),
spostalo: è la causa più comune di «il modulo non compare in Foundry».

### Passo 4 — Copia i file di traduzione per Babele

Dentro `Data`, crea la cartella:

```text
Data/traduzioni-dolmenwood-it/
```

dentro di essa crea la cartella **`it/`**. Poi copia:

- `mappings.json` → `Data/traduzioni-dolmenwood-it/mappings.json`
- i tre file di `translations/it/` → `Data/traduzioni-dolmenwood-it/it/`

Risultato:

```text
Data/
└── traduzioni-dolmenwood-it/
    ├── mappings.json
    └── it/
        ├── dolmenwood.classes.json
        ├── dolmenwood.kindreds.json
        └── dolmenwood.maps.json
```

⚠️ Il nome `it` è in minuscolo, `mappings.json` sta nella cartella madre (non dentro `it/`).

### Passo 5 — Installa sistema e moduli in Foundry

Riapri Foundry (senza ancora lanciare il mondo) e, nella schermata di configurazione:

1. **Sistema Dolmenwood**: scheda *Game Systems* → *Installa sistema* → cerca
   **Dolmenwood** e installalo (versione 2.7.1).
2. **Babele e lib-wrapper**: scheda *Add-on Modules* → *Installa modulo* → cerca
   **Babele** e installalo; ripeti per **lib-wrapper** se non viene installato da solo.
3. **Crea il mondo** (se non ce l'hai): scheda *Worlds* → *Create World* → titolo a
   piacere, sistema **Dolmenwood**.
4. **Avvia il mondo** e apri **Manage Modules**: spunta
   **Babele**, **lib-wrapper** e **Dolmenwood IT** (*Traduzione Italiana Dolmenwood*).
   Premi **Save**.

### Passo 6 — Scegli la lingua italiana

Nel mondo: ingranaggio **Configure Settings** → **Core** → **Language** → **Italiano**,
poi salva. Se Foundry chiede di ricaricare, ricarica la pagina (F5).

### Passo 7 — Collega Babele alla cartella di traduzione

Sempre in **Configure Settings** → **Module Settings** → **Babele** →
**Translation Files Directory**: scrivi esattamente

```text
traduzioni-dolmenwood-it
```

Salva e ricarica il mondo (F5). Questa impostazione dice a Babele di leggere
`Data/traduzioni-dolmenwood-it/`.

### Passo 8 — Verifica che funzioni

Apri i compendi del sistema Dolmenwood nella barra laterale: **Classi**, **Stirpi**,
**Mappe** (compreso l'**Avvio Rapido**). I nomi e i testi devono comparire in italiano;
anche l'interfaccia e i pulsanti saranno in italiano.

---

## 3. Se qualcosa non va

| Sintomo | Cosa controllare |
|---|---|
| Il modulo non compare in *Manage Modules* | `module.json` deve essere in `Data/modules/dolmenwood-it/module.json` (non in una sottocartella in più) |
| I compendi sono ancora in inglese | Babele attivo; lingua *Italiano*; cartella `Data/traduzioni-dolmenwood-it/` con `mappings.json` e `it/*.json`; impostazione Babele `traduzioni-dolmenwood-it` salvata e mondo ricaricato |
| L'interfaccia è in inglese | modulo **Dolmenwood IT** attivo in *Manage Modules* e lingua *Italiano* |
| Foundry segnala incompatibilità | servono Foundry **14** e sistema Dolmenwood **2.7.1** (o versioni compatibili dichiarate in `module.json`) |
| Compare un errore di Babele | manca **lib-wrapper** o Babele è di una versione diversa da 2.9.x |

---

## 4. Aggiornare la traduzione

Scarica di nuovo lo ZIP dal repository e ripeti i passi 3 e 4, sovrascrivendo i file.
Nessun dato del tuo mondo viene toccato.

---

## 5. Contenuto del repository

| Percorso | Cosa traduce |
|---|---|
| `module.json` | descrizione del modulo per Foundry |
| `lang/it.json` | interfaccia e messaggi |
| `lang/it-traits.json` | tratti |
| `lang/it-classes.json` | classi |
| `lang/it-kindreds.json` | stirpi |
| `translations/it/dolmenwood.classes.json` | compendio classi |
| `translations/it/dolmenwood.kindreds.json` | compendio stirpi |
| `translations/it/dolmenwood.maps.json` | compendio mappe + Avvio Rapido |
| `mappings.json` | come Babele collega i campi dei compendi alle traduzioni |

---

## Crediti

Dolmenwood © Necrotic Gnome (<https://necroticgnome.com/>).
Testi originali, sistema e marchi sono di Necrotic Gnome.

Questa è una traduzione di comunità, **non affiliata né approvata** da Necrotic Gnome.
Nessun contenuto del modulo a pagamento è incluso.

## Licenza

Nessuna licenza: il repository non concede diritti su testi o marchi di Necrotic Gnome.
Il lavoro di traduzione è fornito così com'è, per uso personale e di comunità.
