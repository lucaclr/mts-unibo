# Progetto GEPID — Sito web

Sito statico per il progetto del corso GEPID (Università di Bologna):
**la Domus del Chirurgo di Rimini nel knowledge graph ArCo, fra lacune di rappresentazione e LLM.**
HTML/CSS/JS puro, senza build — pronto per **GitHub Pages**.

## File

| File | Contenuto |
|------|-----------|
| `index.html` | Home: titolo, abstract, team, link rapidi |
| `topic.html` | La Domus del Chirurgo, Eutyches, contesto e fonti |
| `methodology.html` | Percorso di scoperta del gap + gap a 4 livelli |
| `sparql.html` | Le 8 query reali con keyword e risultati |
| `prompts.html` | Le 3 tecniche di prompting + confronto LLM |
| `challenges.html` | Le sfide incontrate e le soluzioni |
| `report.html` | La relazione completa |
| `styles.css` | Foglio di stile condiviso |
| `main.js` | Menu mobile + evidenziazione link attivo |
| `prompts/` | I quattro prompt inviati agli LLM (A zero-shot, B few-shot, C CoT, D validazione) |
| `rdf/` | `domus_enrichment.ttl` (arricchimento RDF, 113 triple) + report di validazione |
| `sparql-checks/` | Query SPARQL di controllo sull'arricchimento proposto |

## Cosa resta da completare

Cercate i riquadri gialli **«✎ DA COMPLETARE»**: ognuno indica cosa inserire.
In sintesi mancano solo i contenuti che dipendono dal vostro gruppo:
- i **nomi del team** (`index.html`)
- i **modelli LLM** usati e i relativi **prompt e risposte** (`prompts.html`)
- le **conclusioni** finali (`report.html`)

Tutta la parte di indagine SPARQL e di formulazione del gap è già scritta con i dati reali.

## Pubblicare su GitHub Pages

1. Crea un repository pubblico (es. `gepid-domus-chirurgo`).
2. Carica tutti i file nella radice del repository.
3. Repo → **Settings → Pages**.
4. *Build and deployment → Source* → **Deploy from a branch**.
5. Branch `main`, cartella `/ (root)` → **Save**.
6. Dopo un minuto il sito è online su `https://<utente>.github.io/gepid-domus-chirurgo/`.
7. Inserisci l'URL nel footer (link «GitHub»).

> Le linee guida chiedono che *tutto il codice e il materiale siano pubblici su GitHub*: committate
> anche i file `.rq` delle query e i file di testo dei prompt.

## Stato dei requisiti

- [x] Homepage con titolo, abstract, team
- [x] Menu fisso, identico e nella stessa posizione su ogni pagina
- [x] Sezione argomento con contesto
- [x] Sezione metodologia (gap, metodo, strumenti)
- [x] Pagine con tutte le query SPARQL + risultati di esempio
- [x] Discussione delle sfide
- [x] Tutte le keyword SPARQL: OPTIONAL, DISTINCT, UNION, FILTER, REGEX, LIMIT, ORDER BY
- [x] Link a entità esterne navigabili (Wikipedia, Wikidata, ArCo, catalogo)
- [x] Le 3 tecniche di prompting con prompt reali (zero-shot, few-shot, chain-of-thought) → `prompts.html`, `prompts/`
- [x] Confronto di ≥2 LLM (ChatGPT 5.5 extended, Gemini 3.5 extended) → `prompts.html`
- [ ] **Pubblicazione su GitHub** → vedi sopra
