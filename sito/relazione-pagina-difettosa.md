# Relazione su `04_Allegato_PaginaDifettosa.html`

## Difetti rilevati dal validatore W3C (raggruppati per causa)

### 1. Mancanza della dichiarazione `<!DOCTYPE html>`
- **Messaggio del validatore:** `Start tag seen without seeing a doctype first. Expected e.g. <!DOCTYPE html>.`
- **Traduzione:** Visto un tag di apertura senza aver visto prima un doctype. Atteso ad esempio `<!DOCTYPE html>`.
- **Correzione:** Aggiunta `<!DOCTYPE html>` all'inizio del documento.

### 2. Mancanza dell'attributo `lang` su `<html>`
- **Messaggio del validatore:** `Consider adding a lang attribute to the html start tag to declare the language of this document.`
- **Traduzione:** Valuta di aggiungere un attributo `lang` al tag di apertura `html` per dichiarare la lingua del documento.
- **Correzione:** Impostato `<html lang="it">`.

### 3. Mancanza della dichiarazione di codifica dei caratteri (`<meta charset="utf-8">`)
- **Messaggio del validatore:** `The character encoding was not declared. Proceeding using windows-1252.` (e avvisi correlati sulla codifica non dichiarata).
- **Traduzione:** La codifica dei caratteri non è stata dichiarata. Si procede usando `windows-1252`.
- **Correzione:** Aggiunto `<meta charset="utf-8">` dentro `<head>`.

### 4. Mancanza dell'elemento `<title>` in `<head>`
- **Messaggio del validatore:** `Element head is missing a required instance of child element title.`
- **Traduzione:** All'elemento `head` manca un'istanza obbligatoria dell'elemento figlio `title`.
- **Correzione:** Aggiunto `<title>Pallavolo Marconi</title>` dentro `<head>`.

### 5. Uso dell'attributo deprecato `bgcolor` su `<body>`
- **Messaggio del validatore:** `The bgcolor attribute on the body element is obsolete. Use CSS instead.`
- **Traduzione:** L'attributo `bgcolor` sull'elemento `body` è obsoleto. Usa invece i CSS.
- **Correzione:** Rimosso `bgcolor="#ffffcc"` da `<body>` senza aggiungere stile.

### 6. Uso dell'elemento obsoleto `<center>`
- **Messaggio del validatore:** `The center element is obsolete. Use CSS instead.`
- **Traduzione:** L'elemento `center` è obsoleto. Usa invece i CSS.
- **Correzione:** Rimosso `<center>` e `</center>` attorno a `<h1>Pallavolo Marconi</h1>`.

### 7. Mancanza dell'attributo `alt` su `<img>`
- **Messaggio del validatore:** `An img element must have an alt attribute, except under certain conditions...`
- **Traduzione:** Un elemento `img` deve avere un attributo `alt`, salvo determinate condizioni.
- **Correzione:** Poiché il file immagine non esiste ed è assente nella distribuzione, l'elemento `<img>` è stato sostituito con un paragrafo che dichiara l'assenza dell'immagine.

### 8. Paragrafo `<p>` inserito direttamente dentro `<ul>`
- **Messaggio del validatore:** `Element p not allowed as child of element ul in this context.` (e messaggi correlati sulla chiusura implicita di `<ul>`).
- **Traduzione:** L'elemento `p` non è consentito come figlio dell'elemento `ul` in questo contesto.
- **Correzione:** Spostato il paragrafo `<p>Il numero dei liberi dipende dalla categoria.</p>` fuori dalla lista `<ul>`.

### 9. Lista `<ul>` mai chiusa con `</ul>`
- **Messaggio del validatore:** Genera più messaggi a catena (chiusura implicita della lista all'incontro di intestazioni o altri elementi di blocco, e anomalie nella struttura successiva).
- **Traduzione:** Tag di chiusura `</ul>` mancante; il parser chiude implicitamente la lista in punti non previsti.
- **Correzione:** Inserito il tag di chiusura `</ul>` subito dopo l'ultima voce `<li>Liberi: 2</li>`.

### 10. Annidamento incorretto tra `<p>` e `<strong>`
- **Messaggio del validatore:** `End tag p seen, but there were open elements.` / `Unclosed element strong.`
- **Traduzione:** Visto il tag di chiusura `p`, ma c'erano elementi aperti / Elemento `strong` non chiuso.
- **Correzione:** Chiuso `</strong>` prima di `</p>`.

### 11. `id` duplicato (`id="ruolo"`) nel modulo
- **Messaggio del validatore:** `Duplicate ID ruolo.`
- **Traduzione:** ID `ruolo` duplicato.
- **Correzione:** Rinominato il secondo campo con `id="anno"` per renderlo univoco.

### 12. `for` della prima etichetta non corrispondente all'`id` del relativo input
- **Messaggio del validatore:** `The for attribute of the label element must refer to a non-hidden form control.` (se riferito a un `id` inesistente come `nome`, mentre l'input ha `id="nominativo"`).
- **Traduzione:** L'attributo `for` dell'elemento `label` deve riferirsi a un controllo di modulo non nascosto.
- **Correzione:** Allineato `<label for="nominativo">` all'attributo `id="nominativo"` dell'input.

---

## Difetti non rilevati (o non risolti dal solo controllo sintattico) dal validatore

### 13. Salto nella gerarchia dei titoli (`<h1>` -> `<h3>` -> `<h1>` -> `<h3>`)
- **Descrizione del problema:** Dopo `<h1>Pallavolo Marconi</h1>` si passa direttamente ad `<h3>La squadra</h3>` (saltando `<h2>`), poi compare un secondo `<h1>Il roster</h1>` e infine `<h3>Come si entra in squadra</h3>`.
- **Traduzione:** Gerarchia delle intestazioni non coerente, con livelli saltati e più titoli di primo livello.
- **Correzione:** Mantenuto un solo `<h1>` per il titolo principale della pagina e trasformate le intestazioni delle sezioni in `<h2>`.

### 14. Testo del collegamento poco descrittivo ("clicca qui")
- **Descrizione del problema:** Il link usa il testo generico `clicca qui`, che non spiega dove porta la destinazione quando letto fuori contesto.
- **Traduzione:** Etichetta del collegamento non informativa sulla destinazione.
- **Correzione:** Riscritto il testo del collegamento in modo che indichi dove porta (`vai alla pagina principale del sito`).

### 15. Percorso immagine rotto verso file non distribuito (`immagini/squadra.svg`)
- **Descrizione del problema:** `<img src="immagini/squadra.svg" ...>` punta a un file assente nel pacchetto distribuito.
- **Traduzione:** Riferimento a risorsa grafica inesistente nella cartella del progetto.
- **Correzione:** Documentata l'assenza del file e sostituito l'elemento `<img>` con un paragrafo che dichiara che l'immagine non è disponibile.

### 16. Percorso del collegamento rotto verso pagina inesistente (`contatti.html`)
- **Descrizione del problema:** `<a href="contatti.html">` punta a una pagina non presente in questa consegna/cartella.
- **Traduzione:** Collegamento ipertestuale verso un file HTML non esistente.
- **Correzione:** Documentato il collegamento rotto e reindirizzato `href` verso `index.html`, aggiornando il testo del link.