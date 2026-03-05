# 👁 IG Follow Checker

Controlla chi non ti segue back su Instagram — senza API, senza login, senza rischio ban.

Tutto gira **nel tuo browser**. Nessun dato viene inviato a server esterni.

---

## 📦 Cosa c'è in questa cartella

| File | Descrizione |
|------|-------------|
| `instagram-checker.html` | L'app — aprila nel browser |
| `server.js` | Server locale opzionale (non più necessario) |
| `README.md` | Questo file |

---

## 🚀 Modalità di utilizzo

### Modalità 1 — ZIP (consigliata, zero rischi)

La più sicura: nessuna interazione con Instagram in tempo reale.

1. Vai su Instagram → **Impostazioni** → **Il tuo account** → **Scarica le tue informazioni**
2. Seleziona formato **JSON** e richiedi il download
3. Attendi la mail da Instagram (può richiedere da pochi minuti a 48 ore)
4. Scarica lo ZIP ricevuto
5. Apri `instagram-checker.html` nel browser
6. Trascina lo ZIP nell'area di upload
7. Leggi i risultati

---

### Modalità 2 — Live (DevTools)

Per un controllo rapido senza aspettare l'export.

> ⚠️ Usala **max 1-2 volte a settimana**. Lo script usa la tua sessione già attiva e non effettua login automatici.

1. Apri `instagram-checker.html` → tab **⚡ Live**
2. Copia lo script mostrato nell'app
3. Vai su **instagram.com** nel browser (assicurati di essere loggato)
4. Apri la console DevTools (`F12` su desktop, vedi sotto per iOS)
5. Incolla lo script e premi Invio
6. Clicca **OK** al popup di conferma
7. Vai sul tuo profilo → clicca **Follower** → scorri fino in fondo
8. Torna al profilo → clicca **Following** → scorri fino in fondo
9. Clicca il **bottone verde** in basso a destra → i dati vengono copiati negli appunti
10. Torna sull'app → sezione **Incolla JSON** → incolla → **Analizza JSON**

---

## 🖥️ Windows — Uso locale

### Requisiti
- Un browser moderno (Chrome, Edge, Firefox)
- Nessuna installazione richiesta per la modalità ZIP

### Avvio rapido
1. Scarica `instagram-checker.html`
2. Fai doppio clic sul file — si apre nel browser
3. Usa la modalità ZIP o Live come descritto sopra

### Aprire la Console DevTools su Windows
- **Chrome / Edge:** `F12` oppure `Ctrl + Shift + J`
- **Firefox:** `F12` oppure `Ctrl + Shift + K`
- Vai sulla tab **Console**

---

## 📱 iOS — Uso da Safari

Su iPhone/iPad la procedura è leggermente diversa perché Safari su iOS non ha DevTools integrati. Usa il metodo con Mac collegato, oppure il metodo Eruda (solo per la modalità Live).

### Metodo A — Safari Remote Inspector (richiede Mac)

1. Su iPhone: **Impostazioni** → **Safari** → **Avanzate** → attiva **Web Inspector**
2. Collega iPhone al Mac via USB
3. Su Mac, apri Safari → menu **Sviluppo** → seleziona il tuo iPhone → seleziona la tab Instagram
4. Si apre la console DevTools del Mac collegata al browser iPhone
5. Incolla lo script e procedi normalmente

### Metodo B — Eruda (solo modalità Live, nessun Mac necessario)

Eruda è una console DevTools che gira direttamente nel browser mobile.

1. Vai su `instagram.com` su Safari iOS
2. Nella barra degli indirizzi, incolla questo e premi Invio:
```
javascript:(function(){var s=document.createElement('script');s.src='https://cdn.jsdelivr.net/npm/eruda';document.head.appendChild(s);s.onload=function(){eruda.init()}})()
```
3. Apparirà un'icona ⚙️ in basso a destra — toccala per aprire la console
4. Vai sulla tab **Console**
5. Incolla lo script di IGChecker e premi Invio
6. Scorri followers e following, poi tocca il bottone verde

> 💡 Su iOS il clipboard funziona solo su **HTTPS**. Se apri il file in locale (`file://`), usa la versione deployata online (vedi sezione Deploy).

### Modalità ZIP su iOS
Funziona perfettamente senza nessun setup:
1. Richiedi l'export da Instagram (puoi farlo dall'app)
2. Scarica lo ZIP quando arriva la mail
3. Apri `instagram-checker.html` da Safari (versione online) e carica lo ZIP

---

## 🌐 Deploy online (consigliato per uso da telefono)

Fare il deploy online ti permette di aprire l'app da qualsiasi dispositivo senza trasferire file.

### Opzione 1 — Netlify Drop (più semplice, gratis)

1. Vai su [netlify.com/drop](https://netlify.com/drop)
2. Trascina `instagram-checker.html` nella pagina
3. Netlify genera un URL `https://...netlify.app` in pochi secondi
4. Apri quell'URL da qualsiasi dispositivo

### Opzione 2 — GitHub Pages (gratis, URL stabile)

1. Crea un repository su [github.com](https://github.com) (può essere privato)
2. Carica `instagram-checker.html` e rinominalo `index.html`
3. Vai su **Settings** → **Pages** → seleziona branch `main` → **Save**
4. L'app sarà disponibile su `https://tuousername.github.io/nomerepository`

### Opzione 3 — Cloudflare Pages (gratis, CDN globale)

1. Vai su [pages.cloudflare.com](https://pages.cloudflare.com)
2. Crea un progetto con **Direct Upload**
3. Carica `instagram-checker.html` rinominato `index.html`
4. Ottieni un URL `https://....pages.dev`

> ✅ Tutte e tre le opzioni forniscono **HTTPS automatico**, necessario per il clipboard su iOS e per la modalità Live.

---

## 🔒 Privacy & Sicurezza

- **Nessun dato viene inviato a server esterni** — tutto il processing avviene nel tuo browser
- Lo ZIP di Instagram viene letto localmente e mai caricato da nessuna parte
- Lo script Live usa la tua sessione già attiva — non salva né trasmette credenziali
- Il file HTML non contiene tracker, analytics o dipendenze esterne (eccetto JSZip caricato da CDN)
- Puoi aprire il file con un editor di testo per verificarne il contenuto in qualsiasi momento

---

## ❓ Problemi comuni

**Lo ZIP non viene riconosciuto**
→ Assicurati di aver selezionato formato **JSON** (non HTML) quando hai richiesto l'export da Instagram.

**Il bottone verde non appare**
→ Lo script è attivo ma non ha ancora intercettato dati. Assicurati di scorrere la lista followers **dopo** aver incollato lo script, non prima.

**"📋 Vedi console" invece di "📋 Copiato!"**
→ Il clipboard non è disponibile (probabilmente stai usando `file://` invece di `https://`). Fai il deploy online oppure copia manualmente il JSON dalla console.

**I conteggi sembrano sbagliati**
→ Instagram carica gli utenti in batch da ~50. Se non hai scrollato fino in fondo, alcuni utenti potrebbero mancare. Riprova scrollando più lentamente.
