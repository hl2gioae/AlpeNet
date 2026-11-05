# ALPENET Connected Edition V3 — rapporto di verifica

Data: 2 novembre 2026. Il collaudo riguarda la demo statica ricompilata e i suoi sorgenti. La piattaforma Next.js full-stack conserva i flussi preesistenti; per le sue prove iniziali vedere `TEST-REPORT.md`. Nessuna nuova verifica API o migrazione full-stack è attribuita a questa release.

## Controlli automatici

| Controllo | Esito |
| --- | --- |
| Build statica | 25 pagine applicative più pagina 404, bundle V3 e risorse locali |
| Vitest | 71 test superati su 71, in 5 file |
| Test preesistenti | 17 unitari, 19 di logica V2, 11 DOM/PDF V2: tutti superati |
| Nuova logica V3 | 14 test superati |
| Nuovi flussi DOM V3 | 10 test superati |
| TypeScript, `tsc --noEmit` | Superato |

Le nuove prove verificano domanda simultanea e margine, saturazione distinta in upload/download, limite locale, zero attività, soglie del modello, normalizzazione dei dati corrotti, dati iniziali non modificati, salvataggi ammessi, filtri e fallback tecnologico. I test DOM coprono home interattiva, atlante, scenari del percorso, planner, salvataggio esplicito, ripristino, curiosità, glossario, ricerca globale, compatibilità dei preferiti V2 e cancellazione dei dati locali dalla pagina Privacy.

I test DOM usano Happy DOM sul bundle locale compilato, con caricamenti esterni disabilitati: verificano il comportamento, non il rendering. La build viene eseguita automaticamente prima di `npm test`. Nessuna dipendenza nuova è stata introdotta per la V3.

## Prove interattive in Chrome

- Homepage ridisegnata, pannello capacità/reattività/upload e menu Esplora aperto e navigabile.
- Atlante: selezione GPON, capacità di sistema e spiegazione aggiornate.
- Percorso: scenario gaming, spostamento al servizio remoto e arresto del pulsante al sesto nodo.
- Planner: inserimento di un backup e profilo 100/20 Mbit/s; domanda di esempio 69/109 Mbit/s prima del margine, 86,3/136,3 Mbit/s visualizzati con margine del 25%; superamento in upload correttamente indicato. Salvataggio locale confermato.
- Export del progetto JSON: evento di download ricevuto dal browser e conferma nell'interfaccia.
- Radar: ricerca DNSSEC, apertura della spiegazione con collegamenti a RFC 4033 e 8484, salvataggio della curiosità.
- Ricerca globale: il nuovo planner trovato nel menu di ricerca.
- Tema chiaro/scuro: homepage ispezionata visivamente in entrambi i temi.
- Menu mobile: apertura nella vista CSS da 390 px e navigazione al nuovo atlante completate.

Non sono stati inseriti o trasmessi indirizzi reali ai gestori di copertura. Le prove riguardano dati sintetici e scelte didattiche.

## Rendering responsive controllato

È stato utilizzato un harness di QA separato dai file distribuiti, con pagine della demo in iframe della larghezza CSS indicata. Il motore è Chrome desktop: questo metodo esercita il layout responsive, ma non emula hardware, touch, Safari o le barre di un browser mobile reale.

| Larghezza iframe | Pagine controllate | Larghezza utile rilevata | Overflow orizzontale del documento |
| --- | --- | --- | --- |
| 320 px | Home, atlante, percorso, planner, Radar, configuratore | 305 px, esclusa scrollbar | Nessuno |
| 390 px | Home | 375 px, esclusa scrollbar | Nessuno |
| 768 px | Home, atlante, percorso, planner, Radar, configuratore | 753 px, esclusa scrollbar | Nessuno |

Home, planner, configuratore e menu mobile sono stati inoltre ispezionati tramite screenshot alle larghezze ridotte. Le dimensioni del documento sono state lette dal DOM, confrontando `scrollWidth` e `clientWidth`. La navigazione contestuale può scorrere nel proprio contenitore alle larghezze minime. Il menu mobile è stato aperto e il collegamento all'atlante ha caricato la pagina prevista nell'iframe da 390 px. Non viene presentato come collaudo su hardware mobile reale.

## Packaging e limiti

`scripts/package.py` verifica tutti i 26 HTML, i riferimenti locali `href`/`src`/`srcset`, un solo h1 per pagina, WOFF2, PDF facsimile, CRC ed estrazione dei due ZIP. Esclude bundle V1/V2 obsoleti, credenziali locali, file `.env` reali, dipendenze, database di test e cache; controlla l'assenza di chiavi private PEM nei sorgenti.

Non sono stati eseguiti deploy sull'account Netlify, collaudi Safari/iOS/Android/Firefox/Edge, Lighthouse, Core Web Vitals, audit WCAG, nuovi benchmark HTTP della linea, carichi concorrenti o integrazioni API wholesale. La suite V2 verifica la diagnostica HTTP con risposte controllate; le prove HTTP reali della V2 restano documentate nel suo rapporto, senza attribuirle alla V3.

Le curiosità sono contenuti editoriali con fonti, non notizie live. L'atlante, il percorso e il planner sono strumenti didattici. La copertura si completa sui portali Open Fiber e FiberCop e non viene importata automaticamente.

Evidenze sintetiche: `docs/test-evidence/static-v3-results.json`. Il riepilogo ZIP viene prodotto accanto agli archivi come `output/verification.json`. Queste verifiche non costituiscono un audit di sicurezza completo.
