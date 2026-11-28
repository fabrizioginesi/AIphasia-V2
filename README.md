# 🗣️ AIAphasia

AIAphasia è un progetto che mappa l'intersezione tra intelligenza artificiale e afasiologia clinica — catalogando come gli strumenti basati su IA (terapie digitali adattive, classificatori diagnostici ASR/NLP, modelli prognostici di machine learning, decodificatori BCI del linguaggio interiore, AAC generativa) vengono applicati alla diagnosi, prognosi, trattamento e comunicazione assistita dell'afasia, confrontando questo panorama con la reale eterogeneità clinica del disturbo.

Il risultato è un'ontologia OWL formale e un knowledge graph popolato che copre **40 strumenti/studi IA (2007–2026)**, **2572 triple RDF**, validate con il reasoner HermiT (nessuna inconsistenza logica).

L'ontologia ruota attorno a una domanda: **quale aspetto dell'afasia affronta questo strumento?** Gli *aspetti* (`AphasiaAspect`) sono cinque famiglie: le funzioni cliniche valutate al letto del paziente (fluenza, denominazione, ripetizione, comprensione, lettura, scrittura, articolazione, produzione di discorso continuo), i domini linguistici, le modalità comunicative, i domini extra-linguistici e i costrutti clinici trasversali (presenza di afasia, gravità, identità sindromica, esito e recupero, substrato lesionale, comunicazione funzionale). Ogni sindrome è un **profilo diagnostico**: gli aspetti che compromette (`impairsAspect`) e quelli che preserva (`preservesAspect`), tratti dalla pratica clinica dell'esame al letto del paziente. Sei **classi definite sui profili** (profilo non fluente/fluente, comprensione compromessa/preservata, ripetizione compromessa/preservata) sono classificate dal reasoner senza asserire a mano l'appartenenza; due property chain derivano la rilevanza di un'applicazione (`isRelevantToAphasiaType`) e di uno strumento (`toolRelevantToAphasiaType`) per una sindrome a partire dagli aspetti che affronta e che la sindrome compromette. Il percorso diagnostico (differenziazione, linguaggio spontaneo, denominazione, ripetizione, comprensione, lettura e scrittura, test formali, imaging) e le condizioni da escludere (delirium, disartria grave, deficit uditivi e visivi) sono modellati esplicitamente.

Gli strumenti sono modellati come `ClinicalApplication` reificate, allineate a DOLCE-Ultralite (pattern Descriptions & Situations), con vincoli di cardinalità qualificata, livello di evidenza a 5 punti e limiti dichiarati. A livello di singolo dominio linguistico/modalità l'ontologia è allineata alla classificazione ICF dell'OMS e documenta i propri Ontology Design Pattern e le proprie domande di competenza negative. Test diagnostici, tecniche IA e domini extra-linguistici portano relazioni proprie (`assessesModality`, `assessesFunction`, `detectsSymptom`, `processesModality`, `associatedExtraLinguisticDomain`) e una proprietà simmetrica (`coOccursWithSymptom`) lega i sintomi co-occorrenti.

Altre caratteristiche: **due classi definite sul catalogo** — `UndifferentiatedByAphasiaSubtype`, operazionalizzata come query SPARQL a mondo chiuso sul catalogo curato dei 40 strumenti, e `HighEvidenceApplication`, derivata da valori dichiarati e quindi inferita da HermiT — che fanno emergere quanto il settore tratti «l'afasia» come categoria indifferenziata e quante applicazioni poggino su evidenza clinica robusta; e una **meta-analisi statistica formalizzata** che confronta gli strumenti IA che lavorano sul comportamento osservabile con quelli che decodificano dal segnale neurale durante il linguaggio interiore/immaginato, con effect size, stime aggregate a effetti casuali e un test di significatività come individui di prima classe nel grafo.

---

## L'ontologia

L'ontologia è modellata in RDF/OWL (Turtle), progettata in Protégé e validata con il reasoner HermiT. Formalizza due domini intrecciati: la conoscenza diagnostica dell'afasia e il panorama degli strumenti IA, connessi tramite `ClinicalApplication` e la proprietà `addressesAspect`.

- **Aspetti dell'afasia e profili diagnostici** — `AphasiaAspect` con cinque famiglie disgiunte (`ClinicalFunction`, `LinguisticDomain`, `CommunicationModality`, `ExtraLinguisticDomain`, `ClinicalConstruct`), 24 aspetti in totale. Ogni sindrome compromette e preserva aspetti (`impairsAspect`, `preservesAspect`, proprietà disgiunte); si asseriscono solo i tratti definitori, mentre i concomitanti frequenti (agrafia, alessia) restano sintomi. Il percorso diagnostico è un insieme ordinato di `DiagnosticStep` che sondano gli aspetti; i test formali valutano le funzioni (`assessesFunction`).
- **Tassonomia clinica** — due rami eziologici, `PostStrokeAphasia` (modello neoclassico di Boston, 8 sindromi, di cui l'afasia globale sotto il ramo non fluente) e `PrimaryProgressiveAphasia` (criteri di Gorno-Tempini et al. 2011, 3 varianti canoniche + una categoria atipica/non classificabile), allineati a ICD-11 (MA80.0) e ICD-10-CM (R47.01), con una nota epistemologica esplicita sullo status contestato del modello categoriale. Domini linguistici, modalità ed extra-linguistici sono allineati dominio per dominio all'ICF (es. `OralComprehension`→b1670, `Acalculia`→b172).
- **Panorama degli strumenti IA** — 40 strumenti/studi su quattro tipi di applicazione disgiunti (`TherapeuticApplication`, `DiagnosticApplication`, `PrognosticApplication`, `AssistiveApplication`), ciascuno con tecnica IA, punteggio di evidenza a 5 livelli, almeno un `Limitation` dichiarato e gli aspetti affrontati. Per funzioni e costrutti, `aspectAssignmentBasis` indica se l'aspetto è dichiarato nella descrizione della fonte (`esplicita`) o dedotto dallo scopo clinico dichiarato (`dedotta`). Nove strumenti portano una **misura di effect size** reificata (Cohen's h), aggregata in due pool a effetti casuali con un confronto formale di significatività.
- **Pattern di progettazione e domande di competenza negative** — l'ontologia nomina i propri Ontology Design Pattern (profilo per aspetti, navigazione bidirezionale con inverse, reificazione n-aria, Classification ODP, tassonomia ortogonale dei limiti, due forme di classe definita, property chain) e documenta quattro domande che **non può** rispondere per limite strutturale di OWL DL (evoluzione temporale, causalità, chiusura del mondo, profili clinici misti) — si veda `negative-competency-questions.md`.

Un solo file:

`ontology/aiaphasia-ontology.ttl` — l'ontologia completa + il knowledge graph popolato (schema e istanze insieme)

---

## Il dataset

`datasets/aiaphasia-tools.csv` — esportazione tabellare dei 40 strumenti mappati (anno, categoria tecnica, sviluppatore, URL fonte, tipo di applicazione, aspetti dell'afasia affrontati).
`datasets/state-of-the-art-analysis.md` — l'analisi completa dello stato dell'arte (crescita nel tempo, maturità dell'evidenza, lacune di copertura per modalità/sottotipo).
`datasets/meta-analysis-direction.md` — la meta-analisi statistica completa: protocollo, calcolo degli effect size, pool a effetti casuali, forest plot, confronto tra le due famiglie di approccio.

---

## Lavori correlati

Tre punti di riferimento si collocano vicino ad AIphasia, e nessuno fa esattamente lo stesso lavoro — individuare lo scarto rispetto a ciascuno è il modo più chiaro per dichiarare il contributo specifico di questo progetto.

- **SNOMED CT** — la terminologia clinica più estesa in uso, centinaia di migliaia di concetti e relazioni che coprono praticamente ogni diagnosi, reperto e procedura in medicina, afasia inclusa. Non fa: non è un sistema di inferenza costruito attorno a una domanda di ricerca specifica; non ha alcuna nozione di "strumento IA", "livello di evidenza" o "effect size aggregato", e nulla al suo interno è pensato per essere interrogato da un reasoner DL su un confronto statistico puntuale.
- **HPO (Human Phenotype Ontology)** — un'ontologia OWL formale dei fenotipi anomali, costruita per lo stesso stile di ragionamento DL che AIphasia impiega, e la più vicina delle tre per rigore di ingegneria ontologica: classi definite, cross-reference verso altre ontologie, uso a scala reale nella diagnostica di malattie rare. Non fa: descrive fenotipi, non gli strumenti costruiti per rilevarli o trattarli, e non porta alcun livello di sintesi dell'evidenza — nessun effect size, nessuna stima aggregata, nulla che somigli a una meta-analisi come cittadino di prima classe nel grafo.
- **ICF (OMS)** — la classificazione che questo progetto riusa effettivamente: domini linguistici e modalità comunicative portano codici ICF espliciti (es. `OralComprehension`→b1670), letti direttamente da uno standard clinico esterno riconosciuto invece che inventati localmente. Non fa: ICF classifica funzione e disabilità in modo descrittivo, non è formalizzata in OWL DL, non porta alcun controllo di consistenza automatico, e non è mai stata pensata per catalogare strumenti IA o la loro evidenza di supporto.

**Cosa c'è di effettivamente nuovo.** Nessun progetto in questo insieme combina un catalogo OWL formale di un campo IA clinico con un livello di sintesi statistica dell'evidenza *dentro lo stesso grafo*: Cohen's h, stime pooled a effetti casuali, eterogeneità I² e un controllo di publication bias sono individui interrogabili via SPARQL, non numeri che vivono in un PDF separato accanto all'ontologia. Questa combinazione — allineamento clinico di livello terminologico (ICF) più rigore formale di livello DL (lo stile di HPO) più una meta-analisi come parte interrogabile del grafo — è la nicchia specifica che nessuno dei due progetti di riferimento occupa.

---

## Validazione formale

Le quattordici domande di competenza cliniche (`sparql/kr01_*.rq` – `sparql/kr14_*.rq`) e le tre query in `sparql/appendix/` sono state eseguite con rdflib contro il grafo attuale (2572 triple). Sono formulate come le porrebbe un professionista (dai segni alla sindrome, dalla sindrome a cosa esaminare e cosa escludere, dall'aspetto compromesso agli strumenti con scopo, evidenza e limiti dichiarati); non chiedono anni di pubblicazione né conteggi bibliometrici. Le query a percorso di proprietà elencano le sotto-proprietà di `addressesAspect`, così funzionano anche senza reasoner.

| Domanda | Risultato osservato |
|---|---|
| kr01 — Dati questi reperti al letto del paziente, quali sindromi restano compatibili? | 5 vignette didattiche; con reperti parziali la risposta è una lista breve (es. fluente con comprensione compromessa: Wernicke, transcorticale sensoriale, svPPA) |
| kr02 — Quale funzione esaminare per distinguere due sindromi? | 24 coppie su 28 post-ictus discriminate da almeno una funzione; 4 non separabili sui tratti asseriti (globale/mista, globale/transcorticale motoria, mista/transcorticale motoria, anomica/conduzione) |
| kr03 — Dossier di una sindrome | 11 sindromi; sede lesionale asserita per Broca, Wernicke e le tre PPA; unica condizione da escludere registrata per Wernicke: delirium |
| kr04 — Dalla sede della lesione alla sindrome | 5 regioni, ciascuna con sindrome e funzioni attese compromesse |
| kr05 — Dal segno alla funzione, al passo al letto, al test | 9 coppie segno–aspetto; 3 senza passo bedside; test registrati solo per agrammatismo, anomia, circonlocuzione, parafasia |
| kr06 — Per Broca, quali strumenti per ciascun aspetto compromesso | 12 righe; evidenza massima livello 3 (pilota), 7 su 12 prototipi sperimentali (livello 4) |
| kr07 — Per aspetto e scopo, quanti strumenti e quale evidenza migliore | Punteggio 5 solo in terapia: denominazione, dominio semantico-lessicale, produzione orale; diagnostico e assistivo al massimo 3, prognostico 2 |
| kr08 — Funzioni con test formale e con strumenti IA | Articolazione e discorso continuo: 0 test formali, 3 e 9 applicazioni IA; lettura: 2 test, 0 applicazioni |
| kr09 — Esaminato di routine ma senza IA | Solo la lettura |
| kr10 — Strumenti che non nominano alcuna sindrome, per aspetto | 16 aspetti con strumenti indifferenziati (mondo chiuso) |
| kr11 — Dossier di uno strumento | 40 righe: scopo, evidenza, aspetti, sindromi target, limiti |
| kr12 — Per sindrome: rilevanti per profilo e dichiarati come target | Conduzione: 4 strumenti la nominano, 1 affronta un aspetto che compromette; nessuno strumento nomina le tre forme transcorticali |
| kr13 — Cosa escludere prima della diagnosi | 5 condizioni; delirium è l'unica confusa con una sindrome (Wernicke) |
| kr14 — Percorso diagnostico con test e applicazioni IA per passo | 8 passi; lettura 2 test e 0 applicazioni; imaging 3 applicazioni |
| appendice a1 — Confronto tra famiglie meta-analitiche | h=0,962/I²=54,5% (comportamentale), h=0,878/I²=84,8% (covert) |
| appendice a2 — Applicazioni con evidenza robusta | 4 su 40; `HighEvidenceApplication` inferisce gli stessi 4 individui via HermiT |
| appendice a3 — Applicazioni indifferenziate per sottotipo | 27 su 40 |

**Controllo leggero stile OOPS! sulla `.ttl`**

- **Domini e range**: tutte le 90 proprietà dichiarate (71 object property, ciascuna non simmetrica con la propria inversa dichiarata, e 19 datatype property) hanno sia `rdfs:domain` sia `rdfs:range`.
- **Cicli e ridondanze**: nessun ciclo nella gerarchia di classi; nessuna asserzione di sottoclasse ridondante.
- **Disgiunzione**: quattro gruppi `owl:AllDisjointClasses` (le otto sindromi foglia post-ictus, `GlobalAphasia` inclusa sotto il ramo non fluente; le 4 varianti PPA; le cinque famiglie di aspetto; le 4 tipologie di `ClinicalApplication`), più `NonFluentAphasia` disgiunta da `FluentAphasia` e `impairsAspect` disgiunta da `preservesAspect`.
- **Classi senza istanze asserite**: le 12 sindromi foglia sono classi e individui nominati (punning), così possono fungere da valore di `targetsAphasiaType` e da soggetto di `impairsAspect`; le 10 classi definite sono popolate solo per inferenza; le altre sono classi astratte di raggruppamento o stub locali DOLCE.
- **HermiT**: zero classi inconsistenti. Le classi di profilo inferiscono: non fluente 5 sindromi (Broca, transcorticale motoria, globale, transcorticale mista, nfvPPA), fluente 5 (Wernicke, conduzione, transcorticale sensoriale, anomica, svPPA), comprensione preservata 3, comprensione compromessa 5, ripetizione preservata 3, ripetizione compromessa 4 (Broca, conduzione, lvPPA, Wernicke). `AddressedAspect` inferisce 20 dei 24 aspetti; `HighEvidenceApplication` 4 istanze; `UndifferentiatedByAphasiaSubtype` ne inferisce 0, come previsto dalla nota sull'open-world assumption: la query a mondo chiuso `appendix/a3` resta il modo corretto di ottenere il conteggio di 27.

---

## Riprodurre il controllo di consistenza

```bash
pip install rdflib owlready2 --break-system-packages
python3 -c "
import rdflib
g = rdflib.Graph(); g.parse('ontology/aiaphasia-ontology.ttl', format='turtle')
g.serialize(destination='ontology.owl', format='xml')
import owlready2 as owl
onto = owl.get_ontology('file://' + __import__('os').path.abspath('ontology.owl')).load()
with onto:
    owl.sync_reasoner_hermit(infer_property_values=False, debug=0)
print('Classi inconsistenti:', list(onto.inconsistent_classes()))
"
```

---

## Sul progetto

Questo progetto è stato sviluppato come progetto universitario, per esplorare come i metodi di ontology engineering e knowledge graph — comuni nei corsi di Digital Humanities — possano essere applicati a una domanda di informatica clinica: cosa copre davvero l'IA, e cosa non copre ancora, nel trattamento dell'afasia.

## Autori

- (aggiungi qui il tuo nome/handle GitHub)

## Licenza

Ontologia e dataset: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Eventuale codice del sito: MIT (vedi `LICENSE`).
