<p align="center">
  <img src="assets/banner.jpg" alt="Dolmenwood IT — traduzione italiana non ufficiale per Foundry VTT" width="100%">
</p>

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

## Segnalazioni, refusi e collaborazione

**Ogni refuso è benvenuto**: la traduzione è in versione BETA e si corregge grazie a chi la usa.
Segnalare un errore o proporre una correzione è utile e non richiede competenze tecniche, né
tool particolari. Basta un account GitHub gratuito (se non ce l'hai: su github.com premi
**Sign up** e crea un account). Puoi scrivere in italiano o in inglese.

### Segnalare un errore o un refuso (senza toccare i file)

1. Apri la pagina del repository: <https://github.com/grindinote/dolmenwood-it>
2. Clicca la scheda **Issues** in alto, poi il pulsante verde **New issue**.
3. Nel **titolo** scrivi in breve cosa hai trovato (es. «Refuso nel compendio Classi: Bardo»).
4. Nel **testo** indica, con la maggior precisione possibile:
   - dove l'hai visto (quale compendio, scheda o messaggio);
   - il testo sbagliato, se puoi copiato e incollato;
   - il testo corretto che ci dovrebbe essere;
   - una schermata, se ti va (trascinala nel riquadro del testo dell'issue).
5. Clicca **Submit new issue**. Fine: la segnalazione è visibile a tutti e il curatore la
   corregge.

### Proporre direttamente la correzione (pull request, anche dal browser)

Se preferisci correggere tu il testo, puoi farlo direttamente dal sito di GitHub, senza
installare nulla:

1. Trova il file da modificare usando questa tabella:

   | Cosa vuoi correggere | File |
   |---|---|
   | interfaccia, messaggi, schede | `lang/it.json` |
   | tratti | `lang/it-traits.json` |
   | classi (file di interfaccia) | `lang/it-classes.json` |
   | stirpi (file di interfaccia) | `lang/it-kindreds.json` |
   | compendio classi | `translations/it/dolmenwood.classes.json` |
   | compendio stirpi | `translations/it/dolmenwood.kindreds.json` |
   | compendio mappe e Avvio Rapido | `translations/it/dolmenwood.maps.json` |

2. Apri il file su GitHub e clicca l'icona della **matita** (*Edit this file*).
3. Modifica **solo il testo da correggere**, lasciando intatti punteggiatura delle chiavi,
   virgolette, virgole, graffe e numeri/dadi. I file sono JSON: se rompi la struttura
   (una virgola di troppo, una virgola mancante, un doppio apice non chiuso) il modulo
   non carica. Se non sei sicuro, ripiega sull'issue del punto precedente.
4. Clicca **Propose changes** (pulsante verde). GitHub chiede di creare una copia del
   repository (**fork**): accetta pure, è automatico e gratuito.
5. Compila il riquadro **Description** (che cosa hai corretto e perché), poi clicca
   **Create pull request**.
6. La proposta viene esaminata e, se va bene, unita alla traduzione.

In generale: **le segnalazioni sono sempre benvenute**, sia un refuso di una lettera sia una
frase da rifare. Anche un dubbio su un termine di gioco è una segnalazione utile.

### Non te la cavi da solo? Fatti aiutare da un'AI

Se l'installazione o la correzione ti sembrano complicate, puoi farti guidare da un
assistente AI (per esempio ChatGPT, Claude o Gemini): è permesso e non serve esperienza.
Copia e incolla uno dei testi qui sotto, sostituendo quello che è tra parentesi.

**Per l'installazione** (descrivi il tuo sistema: Windows, macOS o Linux):

> Sto installando il modulo Foundry VTT «dolmenwood-it» sul mio computer (Windows/macOS/Linux).
> Leggi le istruzioni di questo README (incollale qui sotto) e guidami passo per passo:
> dimmi dove trovare la cartella Data, quali cartelle creare e cosa copiare dove, e
> chiedimi se un passaggio non è chiaro. Non darmi comandi a cui non posso rispondere.

**Per correggere un refuso**:

> Questo è il file JSON del repository github.com/grindinote/dolmenwood-it (incolla qui il
> contenuto o la porzione di file). Nel testo «(testo sbagliato)» c'è un errore: dovrebbe
> essere «(testo corretto)». Dimmi esattamente come modificare il file mantenendo il JSON
> valido, e controlla che la virgola e le virgolette siano giuste.

**Per capire cosa scrivere in una segnalazione**:

> Aiutami a scrivere una segnalazione (issue) per GitHub in italiano: ho trovato questo
> errore nel modulo dolmenwood-it per Foundry VTT: (descrivi dove, il testo sbagliato e
> quello corretto). Scrivimi titolo e testo pronti da incollare.

Due avvertenze:

- **non incollare dati personali** (password, email, chiavi, numeri di carte): per questo
  lavoro non servono;
- l'AI può sbagliare: **controlla sempre** quello che ti risponde sulle istruzioni di
  questo README, e se ti dice di eliminare o cambiare file che qui non sono nominati,
  fermati e non farlo.

## Crediti

Dolmenwood © Necrotic Gnome (<https://necroticgnome.com/>).
Testi originali, sistema e marchi sono di Necrotic Gnome.

Questa è una traduzione di comunità, **non affiliata né approvata** da Necrotic Gnome.
Nessun contenuto del modulo a pagamento è incluso.

## Licenza

Nessuna licenza: il repository non concede diritti su testi o marchi di Necrotic Gnome.
Il lavoro di traduzione è fornito così com'è, per uso personale e di comunità.
