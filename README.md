# Nutri

Web app minimal per seguire il piano nutrizionale settimanale: pasti del giorno, equivalenze del nutrizionista, dispensa gestita come uno stock di magazzino, lista della spesa automatica, registro di allenamenti e acqua, profilo con fabbisogno stimato e assistente IA (Google Gemini).

## Pubblicarla su GitHub Pages

1. Crea un repository su GitHub (es. `nutri`) e carica tutti i file di questa cartella.
2. Vai su **Settings → Pages**, in *Source* scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, poi **Save**.
3. Dopo un minuto l'app è online su `https://<tuo-utente>.github.io/nutri/`.

## Installarla sul Samsung S25 Ultra

Apri il link con Chrome, tocca il menu ⋮ e scegli **Aggiungi a schermata Home → Installa**. Si apre a schermo intero e funziona anche offline (l'IA richiede la connessione).

## Assistente IA

1. Crea una chiave su https://aistudio.google.com/apikey
2. Nell'app: **Profilo → Assistente IA**, incolla la chiave e tocca *Prova la connessione*.

Con l'IA puoi anche **fotografare i prodotti** dalla scheda Dispensa: riconosce prodotto e peso e li carica dopo la tua conferma.

La chiave resta solo nel browser del telefono, non è nel codice e non finisce nel backup. Non inserirla mai nei file del repository. Modello predefinito: `gemini-3.5-flash-lite` (modificabile nel Profilo).

## Dati

I dati restano nel browser del telefono (localStorage). Da *Profilo → Backup* puoi copiarli e reimportarli altrove.
