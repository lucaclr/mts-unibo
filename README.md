# Progetto GEPID — Sito web

Sito statico per il progetto del corso GEPID (Università di Bologna):
**la Domus del Chirurgo di Rimini nel knowledge graph ArCo, fra lacune di rappresentazione e LLM.**
HTML/CSS/JS puro, senza build — pronto per **GitHub Pages**.

## File principali

| File | Contenuto |
|------|-----------|
| `index.html` | Home: titolo, abstract, team, link rapidi |
| `topic.html` | La Domus del Chirurgo, Eutyches, contesto e fonti |
| `methodology.html` | Percorso di scoperta del gap + gap a 4 livelli |
| `sparql.html` | Le query reali con keyword e risultati |
| `prompts.html` | Workflow LLM: Prompt A-D, confronto ChatGPT/Gemini, decisioni e RDF |
| `challenges.html` | Le sfide incontrate e le soluzioni |
| `report.html` | Relazione finale aggiornata |
| `styles.css` | Foglio di stile condiviso, non modificato |
| `main.js` | Menu mobile + link attivo, non modificato |

## File aggiunti per la parte LLM

| File | Contenuto |
|------|-----------|
| `prompts/prompt-A-zero-shot.txt` | Prompt zero-shot completo |
| `prompts/prompt-B-few-shot.txt` | Prompt few-shot completo con esempi RDF |
| `prompts/prompt-C-cot-controlled.txt` | Prompt Chain-of-Thought controllato |
| `prompts/prompt-D-validation.txt` | Prompt di validazione delle triple |
| `rdf/domus_enrichment.ttl` | Proposta RDF/Turtle finale, integrata dai due modelli e validata localmente |
| `rdf/validation-report.md` | Report di parsing locale Turtle |
| `sparql-checks/check-eutyches-absence.rq` | Verifica presenza di Eutyches in ArCo |
| `sparql-checks/check-direct-provenance-0800675608.rq` | Verifica duplicazioni del legame bene↔sito |
| `sparql-checks/check-surgical-instruments-labels.rq` | Verifica falsi positivi lessicali sul tema chirurgico |
| `sparql-checks/check-site-types.rq` | Verifica dei tipi RDF del sito |
| `sparql-checks/check-existing-subjects-domus.rq` | Verifica di soggetti tematici già presenti sul sito |
| `sparql-checks/check-wikidata-sameas.rq` | Verifica dell'allineamento `owl:sameAs` |

## Criterio di integrazione degli output LLM

La pagina `prompts.html` documenta separatamente gli output prodotti da ChatGPT 5.5 extended e Gemini 3.5 extended per i prompt A, B, C e D. Per ogni prompt sono presenti: testo inviato, risposta di ChatGPT, risposta di Gemini, confronto e decisione progettuale.

La soluzione finale combina:
- la prudenza di ChatGPT nella distinzione fra fatti, inferenze e ipotesi;
- la maggiore ricchezza di Gemini nella modellazione RDF e nella metadocumentazione;
- una revisione umana che mantiene come suggerite o da verificare le triple semanticamente delicate.

Validazione locale RDF: `rdf/domus_enrichment.ttl` è stato letto correttamente con RDFLib, con 113 triple.

## Nota di verificabilità

La grafica, i colori, il menu, il layout e il CSS non sono stati alterati. È stata integrata solo la parte LLM e la relativa relazione.

Restano da completare con dati del gruppo:
- nomi reali dei membri in `index.html`;
- URL GitHub definitivo nel footer;
- eventuale terzo modello solo se il gruppo è composto da più di quattro persone.

## Pubblicare su GitHub Pages

1. Crea un repository pubblico, ad esempio `gepid-domus-chirurgo`.
2. Carica tutti i file nella radice del repository.
3. Repo → **Settings → Pages**.
4. *Build and deployment → Source* → **Deploy from a branch**.
5. Branch `main`, cartella `/ (root)` → **Save**.
6. Dopo un minuto il sito è online su `https://<utente>.github.io/gepid-domus-chirurgo/`.
7. Inserisci l'URL nel footer e nelle slide.

## Stato dei requisiti

- [x] Homepage con titolo, abstract, struttura del team predisposta
- [x] Menu fisso, identico e nella stessa posizione su ogni pagina
- [x] Sezione argomento con contesto
- [x] Sezione metodologia: gap, metodo, strumenti
- [x] Pagine con query SPARQL + risultati di esempio
- [x] Tutte le keyword SPARQL: OPTIONAL, DISTINCT, UNION, FILTER, REGEX, LIMIT, ORDER BY
- [x] Link a entità esterne navigabili
- [x] Tre tecniche di prompting: zero-shot, few-shot, Chain-of-Thought controllato
- [x] Prompt di validazione separato
- [x] Confronto tra due LLM integrato come processo metodologico
- [x] Triple RDF/Turtle proposte e validate sintatticamente
- [x] Query ASK/SELECT di controllo predisposte
- [x] Relazione aggiornata con parte LLM
- [ ] Nomi reali del team
- [ ] Pubblicazione effettiva su GitHub Pages
- [ ] Terzo LLM, solo se richiesto dalla numerosità del gruppo
