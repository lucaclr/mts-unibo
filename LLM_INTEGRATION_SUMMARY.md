# Sintesi integrazione LLM

Intervento correttivo finale sulla parte LLM del progetto Domus del Chirurgo.

## Principio adottato

Gli output forniti per ChatGPT 5.5 extended e Gemini 3.5 extended non sono stati inseriti come file grezzi o semplici allegati. Sono stati usati come evidenza per costruire una narrazione progettuale credibile:

1. invio del Prompt A ai due modelli;
2. confronto degli output;
3. decisione metodologica;
4. passaggio al Prompt B;
5. ripetizione dello stesso schema per Prompt C e Prompt D;
6. produzione di un RDF finale prudente e verificato.

## File modificati

- `prompts.html`: ricostruita come workflow sequenziale prompt → due modelli → confronto → decisione.
- `report.html`: aggiornata la relazione finale con il metodo sequenziale e il rinvio alla pagina degli output separati per prompt e modello.
- `README.md`: aggiornata la struttura dei file e la checklist.
- `LLM_INTEGRATION_SUMMARY.md`: aggiornata questa sintesi.

## File rimossi

- `llm-outputs/`: rimosso perché non utile alla consegna. Il sito deve mostrare il processo metodologico, non allegare le risposte integrali dei modelli.

## Verifica

- `rdf/domus_enrichment.ttl` validato con RDFLib: 113 triple.
- Nessuna modifica a grafica, CSS, colori, layout o menu.
