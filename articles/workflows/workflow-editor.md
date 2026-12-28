<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Editor del flusso di lavoro",
  "description": "",
  "author": ""
}
-->

## Descrizione

L'editor del flusso di lavoro mostra un flusso di lavoro come diagramma. Le fasi sono riquadri e le transizioni sono le linee tra di essi. Puoi aggiungere, modificare, spostare e rimuovere fasi e transizioni nel diagramma, invece che negli elenchi separati.

### Tutorial

* [Flusso di Pubblicazione](jdocmanual?article=user/workflows/workflow).
* [Scenari di Flusso di Lavoro](jdocmanual?article=user/workflows/workflow-scenarios).

### Pagine di aiuto correlate

* [Flussi di lavoro](jdocmanual?article=help/workflows/workflows).
* [Fasi](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Transizioni](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Come Accedere

- Abilita i Flussi di lavoro in **Contenuti → Articoli → Opzioni → Scheda Integrazione**
  dal menu dell'Amministratore. Poi...
- Seleziona **Contenuti → Flussi di lavoro** dal menu dell'Amministratore.
- Seleziona il pulsante nella colonna **Grafico** del flusso di lavoro.

## Screenshot

![editor del flusso di lavoro con tre fasi e tre transizioni](../../../it/images/workflows/workflow-editor/01-workflow-editor.png)

## Il diagramma

Sopra il diagramma vedi il nome del flusso di lavoro, se è abilitato e il numero di fasi e transizioni.

- **Fase** Un riquadro con il nome della fase e il suo stato: Abilitato o Disabilitato. La fase per i nuovi elementi è contrassegnata con Predefinito.
- **Transizione** Una linea con una freccia dalla fase corrente alla fase di destinazione. Il nome della transizione è sulla linea. Una transizione disabilitata ha una linea tratteggiata.
- **Da qualsiasi** Questo riquadro viola non è una fase. Le linee che partono da questo riquadro sono transizioni utilizzabili in ogni fase.

## Aggiungere una fase

1. Seleziona **Aggiungi fase**.
2. Compila il modulo e seleziona **Salva & Chiudi**.
3. Trascina la nuova fase nel posto giusto.

## Aggiungere una transizione

Puoi farlo in due modi:

- Punta su una fase abilitata. Sul bordo appaiono dei punti verdi. Trascina da un punto a un'altra fase abilitata. Il modulo si apre con entrambe le fasi già compilate.
- Seleziona **Aggiungi transizione** e scegli la **Fase corrente** e la **Fase di destinazione** nel modulo. Scegli **Tutti** come fase corrente per una transizione da qualsiasi fase.

Compila il resto del modulo e seleziona **Salva & Chiudi**. Nel modulo imposti anche che cosa fa la transizione e chi può usarla.

## Modificare o rimuovere una fase o una transizione

Punta sulla fase o sul nome della transizione e seleziona il pulsante con i tre puntini. Poi scegli se modificare o rimuovere.

![menu di una fase con le opzioni Modifica fase e Rimuovi fase](../../../it/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- La fase predefinita non può essere rimossa. Imposta prima un'altra fase come predefinita.
- Una fase con transizioni non può essere rimossa. Rimuovi prima le sue transizioni.
- Le fasi e le transizioni rimosse vanno nel cestino e non sono più mostrate nel diagramma. Per ripristinarle o eliminarle definitivamente, apri l'elenco delle fasi o delle transizioni, seleziona **Opzioni Filtro** e scegli lo stato **Cestinato**.

## Disporre il diagramma

- **Spostare una fase** Trascina la fase. La nuova posizione viene salvata automaticamente dopo alcuni secondi. Attendi il messaggio **Tutte le modifiche sono state salvate.** in alto a destra prima di chiudere l'editor.
- **Spostare la vista** Trascina lo sfondo, oppure trascina nella piccola panoramica in basso a sinistra.
- **Zoom** Usa i pulsanti più e meno in basso a destra. Il pulsante sotto di essi, **Adatta Vista**, mostra l'intero diagramma.
- **Panoramica** Seleziona il pulsante della panoramica per nasconderla o mostrarla.

Le posizioni cambiano solo l'aspetto del diagramma, non il funzionamento del flusso di lavoro.

## Vedere il diagramma in un articolo

Anche gli autori e gli editori possono vedere il diagramma, senza poter modificare il flusso di lavoro. Apri un articolo nell'amministrazione o nel sito e seleziona **Vista grafico** accanto a **Fase del flusso di lavoro**. Il diagramma mostra dove può andare l'articolo in seguito.

## Barra degli strumenti

- **Chiudi** Torna all'elenco dei flussi di lavoro.
- **Aiuto** Apre questa pagina di aiuto.
- **Scorciatoie** Mostra le scorciatoie da tastiera.

## Scorciatoie da tastiera

| Tasto | Azione |
| --- | --- |
| Alt + N | Aggiungere una fase |
| Alt + M | Aggiungere una transizione |
| Tab | Andare al gruppo successivo: pulsanti, fasi, transizioni |
| Tasti freccia | Andare all'elemento successivo o precedente del gruppo |
| Invio o Spazio | Selezionare la fase o la transizione e aprirne il menu |
| E | Modificare la fase o la transizione selezionata |
| Canc o Backspace | Rimuovere la fase o la transizione selezionata |
| Maiusc + tasti freccia | Spostare la fase selezionata. Se non è selezionato nulla: spostare la vista |
| Esc | Annullare la selezione |
| `+` o `=` | Ingrandire |
| `-` o `_` | Ridurre |
| F | Adattare l'intero diagramma alla vista |

## Consigli

- Ciò che puoi fare dipende dai tuoi permessi. Se non puoi creare elementi nel flusso di lavoro, i pulsanti **Aggiungi fase** e **Aggiungi transizione** non sono mostrati.
- L'editor è disponibile da Joomla 6.1.
