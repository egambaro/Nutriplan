# Nutri

Web app minimal per seguire il piano alimentare della settimana: pasti del giorno, piano del nutrizionista con equivalenze, dispensa gestita come uno stock di magazzino, lista della spesa automatica, registro di allenamenti e acqua, profilo con BMI e fabbisogno stimato, statistiche e assistente IA.

**App:** https://egambaro.github.io/Nutriplan/

> Nutri non sostituisce il parere di un medico o di un nutrizionista e non è un dispositivo medico. Fabbisogno, BMI e porzioni adattate sono stime.

## Funzioni

- **Oggi:** i 5 pasti del giorno da segnare come mangiati, allenamento, acqua e alimenti fuori piano.
- **Piano:** menù settimanale con i pasti a fisarmonica, sostituzioni secondo le equivalenze del nutrizionista, ricette con l'IA.
- **Dispensa:** quantità in casa, prodotti esauriti o in esaurimento, carico manuale o con foto dei prodotti.
- **Spesa:** lista calcolata dal piano meno quello che c'è in dispensa, più prodotti extra; si copia negli appunti con un tocco.
- **Profilo:** dati personali, BMI, fabbisogno calcolato voce per voce, alimenti che non piacciono (esclusi e sostituiti in automatico), statistiche, piano del nutrizionista, assistente IA, informative e assistenza.

## Piano del nutrizionista

Da **Profilo → Piano del nutrizionista → Carica nuovo piano** puoi caricare un file Word (.docx), un PDF, una foto del piano o un file .json di Nutri. L'IA lo trasforma nel menù settimanale e mostra un'anteprima prima di sostituirlo.

Chi non ha ancora un piano può usare **Genera piano provvisorio con l'IA**: un menù mediterraneo per mantenere un peso sano, segnalato come provvisorio, che rispetta gli alimenti esclusi. Non viene generato per chi ha meno di 18 anni.

## Accesso e dati

Per usare l'app si accede con un account Google. I dati vengono salvati nel Google Drive dell'utente, in una cartella nascosta riservata all'app, e restano sincronizzati tra telefono e computer. Chi ha sviluppato l'app non riceve nessun dato: non ci sono server, statistiche o pubblicità.

## Assistente IA

In **Profilo → Assistente IA** si sceglie il servizio e si inserisce la propria chiave API:

| Servizio | Dove si crea la chiave | Note |
|---|---|---|
| Google Gemini | https://aistudio.google.com/apikey | di solito gratuito per uso personale |
| OpenAI ChatGPT | https://platform.openai.com/api-keys | credito prepagato, non incluso in ChatGPT Plus |
| Anthropic Claude | https://console.anthropic.com/settings/keys | credito prepagato, non incluso in Claude Pro |
| Altro | sito del servizio | qualsiasi servizio compatibile con le API di OpenAI |

L'IA legge il piano del nutrizionista, genera il piano provvisorio, riconosce i prodotti dalle foto e suggerisce alternative e ricette.

La chiave resta solo sul dispositivo: non è nel codice e non viene salvata su Drive. **Non inserirla mai nei file del repository.**

### Aggiornare servizi e modelli

**Profilo → Assistente IA → Aggiorna servizi e modelli** scarica `providers.json` da questo repository e chiede al servizio scelto l'elenco dei modelli disponibili.

Per cambiare i modelli consigliati o i link alle pagine delle chiavi basta modificare `providers.json` su GitHub, senza toccare il codice.

## Installarla sullo smartphone

Al primo avvio l'app spiega come installarla. In Chrome su Android: menu **⋮ → Aggiungi a schermata Home → Installa**. Su iPhone, in Safari: **Condividi → Aggiungi alla schermata Home**. Una volta installata si apre a schermo intero e funziona anche senza connessione; l'IA e la sincronizzazione richiedono internet.

## File del repository

| File | A cosa serve |
|---|---|
| `index.html` | l'app |
| `sw.js` | funzionamento offline |
| `manifest.webmanifest`, `icon.svg`, `icon-*.png` | installazione e icone |
| `providers.json` | servizi e modelli di IA consigliati |
| `privacy.html`, `termini.html` | informativa sulla privacy e termini di servizio |

## Pubblicazione su GitHub Pages

1. Carica tutti i file nella radice del repository.
2. **Settings → Pages → Deploy from a branch**, branch `main`, cartella `/ (root)`, poi **Save**.
3. Per l'accesso con Google, il progetto Google Cloud deve avere l'ID client OAuth (già inserito in `index.html`), l'origine autorizzata `https://egambaro.github.io`, la Google Drive API attiva e il permesso `drive.appdata`.

## Assistenza

Problemi o suggerimenti: **assistant@salmonserenade.com**, oppure dall'app in **Profilo → Assistenza e suggerimenti**.
