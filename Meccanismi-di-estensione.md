# Meccanismi di estensione

Il progetto distingue tra **contenuti** (si aggiungono senza modificare classi) e **regole**
(insiemi chiusi o interfacce).

## Contenuti: nuovi oggetti, nessuna classe modificata
| Cosa | Come |
|---|---|
| Nuova affinità | `new Affinity(Element.AIR, "Tempestomante", ...)` e aggiungerla a `Affinity.all()` |
| Nuova runa | `new Rune("Tempesta", Effect.DAMAGE, 30, 18)` e aggiungerla a `Rune.all()` |
| Nuovo avversario | `new Opponent(...)` e aggiungerlo a `Opponent.all()` |
| Nuovo guardiano | una nuova costante in `EquinoxTrial` |

Grafica e guida leggono questi elenchi, quindi i nuovi contenuti compaiono da soli (menu, pulsanti,
tabelle).

## Regole: interfacce
| Interfaccia | Per estendere |
|---|---|
| `ElementalRule` | una nuova regola sugli elementi (es. modalità senza vantaggi) si scrive come nuova classe o lambda e si passa al `GameController`; duello, Prove e guida si adattano |
| `Activity` | una nuova attività settimanale (es. "Biblioteca") è una nuova classe `implements Activity`, aggiunta alla lista delle attività del controller; il pulsante compare da solo |
| `GameRepository` | un nuovo modo di salvare (database, cloud) è una nuova implementazione scelta in `AcademyApp` |

## Insiemi chiusi (enum)
`Element` ed `Effect` sono enum di proposito: il motore del duello ha codice specifico per ogni
effetto (`switch` in `Duel`) e la ruota dipende dagli elementi. Aggiungere un elemento o un effetto
richiede quindi di aggiornare anche le regole, ed è giusto che il compilatore lo renda esplicito.

## Grafica
L'aspetto è tutto in `academy.css`: per cambiare colori o stile non si tocca il codice Java.
Un'interfaccia diversa (es. testuale) potrebbe riusare `GameController` senza modifiche.

## Possibili estensioni future
* colpi critici o eventi casuali nel duello (nuova logica nel motore, con il suo test);
* oggetti e negozio di pozioni;
* compagni che danno bonus in battaglia;
* più slot di salvataggio (estendendo `GameRepository`).
