# Persistenza

## Cosa si salva
La partita si salva **automaticamente** dopo ogni settimana (attività, duello o Prova).
Si salva una "fotografia" (`SavedGame`) con soli dati semplici:

* nome dello studente, elemento dell'affinità, livello, esperienza;
* elementi e rune conosciuti;
* anno, settimana, numero di Prove fallite.

**Non** si salvano statistiche e incantesimi, perché sono calcolati: al caricamento si ricostruiscono
da affinità, livello, elementi e rune. Un duello in corso non si salva: si salva tra una settimana e
l'altra. Quando lo studente si diploma il salvataggio viene cancellato.

## Dove e in che formato
`FileGameRepository` scrive un file di testo nel formato *Properties* di Java (chiave=valore) in
`~/.accademia-arcana/salvataggio.properties`:

```
studente.nome=Cristiano
studente.affinita=WATER
studente.livello=3
studente.esperienza=40
studente.elementi=WATER,FIRE
studente.rune=Dardo,Barriera,Lancia
percorso.anno=2
percorso.settimana=4
percorso.prove-fallite=1
```

Non servono librerie esterne e il file è leggibile anche a mano. Se il file è danneggiato, viene
lanciata una `PersistenceException` con un messaggio chiaro e "Continua" resta disattivato.

## Classi
| Classe | Ruolo |
|---|---|
| `GameRepository` | **interfaccia**: `save`, `load` (restituisce un `Optional`), `delete` |
| `FileGameRepository` | salvataggio su file Properties |
| `InMemoryGameRepository` | salvataggio in memoria, usato nei test |
| `SavedGame` | record con la fotografia della partita |
| `PersistenceException` | errore di salvataggio/caricamento, indipendente dal formato |

## Come è collegata al resto
`GameController` riceve un `GameRepository` nel costruttore e non sa quale implementazione sta
usando. L'unico punto in cui si sceglie il salvataggio su file è `AcademyApp`:

```java
new GameController(ElementWheel.standard(), FileGameRepository.inUserHome());
```

Per salvare in un database basterebbe scrivere `DatabaseGameRepository implements GameRepository`
e cambiare questa riga.
