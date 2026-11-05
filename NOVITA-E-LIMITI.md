# ALPENET Connected Edition — V3

Major update del 2 novembre 2026 della demo compilata per Netlify Drop. La base funzionale è la V2; il frontend Next.js full-stack resta un progetto separato, con i propri flussi originali. L'archivio sorgenti contiene entrambe le implementazioni.

## Una struttura diversa

La nuova navigazione organizza l'esperienza in Connettività, Esplora, Strumenti e Supporto. Ogni gruppo ha un menu e una navigazione secondaria; il menu mobile offre gli stessi percorsi. Homepage, footer, stile di schede e pagine sono stati riprogettati con una direzione grafica tecnologica, tipografia ordinata, diagrammi vettoriali, tema chiaro/scuro e layout responsive.

La homepage unisce scelta della connessione, spiegazioni e strumenti. Il pannello Network Explorer ha tre viste: capacità, reattività e upload. È uno schema concettuale, senza telemetria o valori di rete inventati.

## Le nuove sezioni

| Percorso | Funzioni |
| --- | --- |
| `/tecnologie/` | Atlante selezionabile GPON, XGS-PON, Wi-Fi 7 e IPv6; distinzioni tra accesso ottico, rete locale e protocollo IP; fonti primarie |
| `/percorso/` | Sei nodi esplorabili: dispositivo, rete di casa, accesso, core IP, interconnessione e servizio. Scenari streaming, gaming e backup; avanzamento manuale |
| `/planner/` | Planner di usi simultanei con contatori, profilo, limite locale e margine; riepilogo calcolato, salvataggio facoltativo e download JSON |
| `/osservatorio/` | Sei curiosità editoriali, ricerca, filtro per argomento, salvataggi e glossario filtrabile di dodici termini |

La ricerca rapida Ctrl+K/Cmd+K comprende anche i nuovi percorsi. L'area personale mostra un riepilogo dello scenario e delle curiosità salvate. Le funzioni V2 — configuratore, PDF, preferiti delle offerte, annotazioni di copertura e Network Lab — sono conservate.

## Come leggere il planner

I valori per attività sono ipotesi didattiche, non requisiti universali o misure della connessione. Sono mostrati accanto a ogni contatore. Il modello usa:

- domanda = somma dei valori delle attività simultanee;
- domanda con margine = domanda × (1 + margine / 100);
- capacità del modello = minimo fra profilo nominale e collegamento locale, per ciascuna direzione.

Le soglie illustrate sono: fino al 75% “C'è margine”, tra il 75% e il 100% “Margine ridotto”, oltre il 100% “Domanda oltre la capacità”. Non vengono modellati latenza, congestione, interferenze, codec, overhead, server remoto o QoS. Nessuna offerta è scelta automaticamente e nessuna copertura viene dedotta dal calcolo.

Il JSON esportato identifica versione e natura didattica dello scenario. Non contiene indirizzi o credenziali. Il planner memorizza le scelte solo premendo Salva; i salvataggi delle curiosità sono azioni esplicite. Il backup V2 resta dedicato ai dati V2; lo scenario V3 ha il proprio export JSON. I salvataggi delle curiosità restano sul browser.

## Fonti, curiosità e copertura

Il Radar è una selezione editoriale del 2 novembre 2026, non un feed di notizie aggiornato automaticamente. I riferimenti includono ITU-T G.9807.1 e G.984.2, l'annuncio Wi-Fi Alliance di Wi-Fi CERTIFIED 7, RFC 4033, 8484 e 8200, Apple Developer e Cloudflare. I testi sono spiegazioni redazionali; non descrivono servizi ALPENET attivi. La conversione bit/byte è un calcolo esplicito, non un risultato di benchmark.

La copertura conserva il comportamento V2: preparazione locale dell'indirizzo e collegamenti ai portali ufficiali Open Fiber e FiberCop. **Gli esiti non sono interrogati o importati automaticamente.** Le note restano manuali e non attestano vendibilità ALPENET. Nessuna partnership è dichiarata.

I test HTTP del Network Lab misurano questo sito; non sono ping ICMP o uno speed test completo della linea. Il download facoltativo usa un campione di 4 MB. Il viaggio dei dati non esegue traceroute né una scansione degli apparati.

## Dati e installazione

La V3 legge i salvataggi V2 senza cancellarli quando viene pubblicata sulla stessa origine (dominio e protocollo). Un nuovo dominio ha un archivio locale distinto; il backup V2 permette di trasferire i suoi dati. I nuovi dati V3 usano una chiave locale separata. La pagina Privacy può cancellare prove, note, configurazioni, scenario casa e curiosità salvate, conservando il tema. Nessun account, analytics o database è introdotto.

Per pubblicare, estrai `ALPENET-STATIC-DEMO.zip` e trascina su Netlify Drop la cartella contenente `index.html`. Nessuna build richiesta. Non è previsto un service worker: HTML e bundle aggiornati sono serviti come normali risorse del sito. CSS e JS hanno nomi V3 per distinguere la precedente build.

Per ricompilare dai sorgenti: `npm ci`, poi `npm run build:static`. `npm test` esegue prima la build. Il rapporto del collaudo è `STATIC-V3-TEST-REPORT.md`, distribuito nella demo come `VERIFICHE.md`.
