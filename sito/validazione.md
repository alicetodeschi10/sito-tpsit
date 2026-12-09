# Relazione di validazione HTML — Sito Alternative Pop

Questo documento raccoglie gli esiti della validazione W3C delle quattro pagine principali del sito (`index.html`, `storia.html`, `discografia.html`, `contatti.html`), le correzioni applicate prima di raggiungere la conformità agli standard e le verifiche manuali effettuate sui difetti che il validatore automatico non può rilevare.

---

## 1. Esiti per ciascuna pagina

### `index.html`
- **Esito iniziale:** `Document checking completed. No errors or warnings to show.` (0 errori, 0 avvisi).
- **Esito finale:** Validata senza errori né avvisi.

### `storia.html`
- **Esito iniziale:** `Document checking completed. No errors or warnings to show.` (0 errori, 0 avvisi).
- **Esito finale:** Validata senza errori né avvisi.


### `discografia.html`
- **Esito iniziale:** 4 errori e 3 avvisi rilevati dal validatore W3C.
- **Esito finale:** `Document checking completed. No errors or warnings to show.` (0 errori, 0 avvisi).

#### Errori e avvisi segnalati prima delle correzioni

1. **Spazi non consentiti nei percorsi delle immagini (`src`) — 4 errori**
   - **Messaggio originale:**
     `Error: Bad value immagini/don't smile at me.jpg for attribute src on element img: Illegal character in path segment. Space is not allowed.`
     *(Segnalato in modo analogo anche per `immagini/when we all fall asleep where do we go.jpg`, `immagini/Happier than ever.jpg` e `immagini/hit me hard and soft.jpg`.)*
   - **Traduzione:** Errore: valore non valido per l'attributo `src` sull'elemento `img`: carattere non consentito nel segmento del percorso. Lo spazio non è ammesso.
   - **Prima ipotesi di correzione (non sufficiente):** Rimuovere solo gli spazi nel codice HTML senza rinominare i file reali nella cartella `immagini/` avrebbe reso i percorsi non funzionanti nel browser (immagini rotte).
   - **Correzione applicata:** Rinominati i quattro file immagine nella cartella `immagini/` eliminando gli spazi (in formato CamelCase: `Don'tSmileAtMe.jpg`, `whenWeAllFallAsleepWhereDoWeGo.jpg`, `HappierThanEver.jpg`, `HitMeHardAndSoft.jpg`) e aggiornati di conseguenza gli attributi `src` in `discografia.html`.

2. **Elementi `<section>` privi di intestazione — 2 avvisi**
   - **Messaggio originale:**
     `Warning: Section lacks heading. Consider using h2-h6 elements to add identifying headings to all sections, or else use a div element instead for any cases where no heading is needed.`
   - **Traduzione:** Avviso: la sezione manca di un'intestazione. Valuta l'uso di elementi `h2-h6` per aggiungere intestazioni identificative a tutte le sezioni, oppure usa un elemento `div` nei casi in cui non sia necessaria un'intestazione.
   - **Correzione applicata:** Inserito `<h2>Album ed EP</h2>` all'interno della prima `<section>` (prima della tabella) e `<h2>Copertine</h2>` all'interno della seconda `<section>`.

3. **Elemento `<article>` privo di intestazione — 1 avviso**
   - **Messaggio originale:**
     `Warning: Article lacks heading. Consider using h2-h6 elements to add identifying headings to all articles.`
   - **Traduzione:** Avviso: l'articolo manca di un'intestazione. Valuta l'uso di elementi `h2-h6` per aggiungere intestazioni identificative a tutti gli articoli.
   - **Correzione applicata:** Aggiunto `<h3>Galleria delle uscite</h3>` all'interno dell'elemento `<article>` che racchiude le copertine.

### `contatti.html`
- **Esito iniziale:** `Document checking completed. No errors or warnings to show.` (0 errori, 0 avvisi).
- **Esito finale:** Validata senza errori né avvisi.
- **Note:** Tutti i controlli del modulo hanno `id` univoci collegati ai rispettivi `label for`, e le sezioni semantiche sono dotate dei relativi titoli (`h1`, `h2`, `h3`).

---

## 2. Difetti che il validatore non avrebbe potuto segnalare e controlli effettuati

Il validatore W3C verifica la correttezza sintattica del codice HTML rispetto agli standard, ma non può valutare la qualità semantica dei contenuti, l'accessibilità reale né la coerenza tra le pagine. Ho quindi controllato manualmente i seguenti aspetti:

- **Corrispondenza reale dei file immagine e maiuscole/minuscole:** Il validatore controlla che l'attributo `src` non contenga caratteri illegali, ma non verifica se il file esista davvero nella cartella `immagini/` né se maiuscole e minuscole coincidano (su server Linux come GitHub Pages i nomi file sono *case-sensitive*). Ho aperto tutte le pagine nel browser verificando che ogni immagine venisse caricata correttamente.
- **Qualità dei testi alternativi (`alt`):** Il validatore segnala se manca l'attributo `alt`, ma non può giudicare se la descrizione sia utile. Ho verificato che le immagini informative (come il sintetizzatore in `storia.html` e le copertine in `discografia.html`) abbiano un `alt` descrittivo e che l'icona decorativa (`vinile.png`) abbia `alt=""`.
- **Gerarchia logica delle intestazioni:** Ho controllato manualmente che in ogni pagina ci sia un solo `<h1>` e che i livelli successivi (`<h2>`, `<h3>`) scendano senza salti.
- **Chiarezza del testo dei collegamenti:** Ho verificato che tutti i link nel menu di navigazione e nell'indice interno di `storia.html` abbiano un testo chiaro e significativo anche letto fuori contesto, evitando formule generiche come "clicca qui".
- **Coerenza strutturale tra le pagine:** Ho controllato che testata (`header`), menu di navigazione (`nav`), barra laterale (`aside`) e piè di pagina (`footer`) fossero presenti e coerenti in tutte e quattro le pagine del sito.