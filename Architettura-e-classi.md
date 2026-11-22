# Architettura e classi

## Strati
Il progetto è diviso in strati, e ogni strato usa solo quelli sotto di lui:

```
view.javafx  →  controller  →  engine  →  model
                     ↓
                persistence
```

* **model**: i dati del gioco (cosa *esiste*). Non conosce né le regole né la grafica.
* **engine**: le regole (cosa *succede*): duelli, attività, Prove.
* **controller**: l'unico punto di ingresso della grafica verso il gioco.
* **persistence**: salvataggio e caricamento.
* **view.javafx**: le schermate. Non contiene regole: mostra i dati e inoltra le azioni.

Model ed engine non importano JavaFX: il gioco potrebbe avere un'altra interfaccia (per esempio
da terminale) riusando tutto tranne la vista.

## model
| Classe | Tipo | Responsabilità |
|---|---|---|
| `student.Stats` | record | le cinque statistiche, immutabili; `plus` e `times` creano nuovi oggetti |
| `student.Progression` | classe | livello ed esperienza; `gain` gestisce i passaggi di livello |
| `student.Affinity` | record | l'affinità ("classe"): elemento, bonus iniziale, crescita per livello |
| `student.Student` | classe | lo studente: compone nome, affinità, progressione e libro degli incantesimi; calcola le statistiche |
| `magic.Element` | enum | i quattro elementi (insieme chiuso: le regole del motore si basano su di essi) |
| `magic.Effect` | enum | cosa fa un incantesimo: danno, scudo, cura |
| `magic.Rune` | record | una runa: nome, effetto, potenza, costo in mana |
| `magic.Spell` | record | un incantesimo = elemento + runa; nome, potenza e costo sono delegati alla runa |
| `magic.Spellbook` | classe | elementi e rune conosciuti (Set senza doppioni); gli incantesimi sono tutte le combinazioni |
| `opponent.Opponent` | record | un avversario: elemento, statistiche, incantesimi, ricompensa |
| `calendar.AcademicYear` | classe | anno (1–5) e settimana (1–5); avanza, passa all'anno dopo o lo ripete |

## engine
| Classe | Responsabilità |
|---|---|
| `duel.ElementalRule` | **interfaccia**: quanto un elemento è efficace contro un altro |
| `duel.ElementWheel` | la ruota degli elementi standard (implementa `ElementalRule`) |
| `duel.Combatant` | un partecipante al duello con vita, mana e scudo *attuali* (adatta sia `Student` sia `Opponent`) |
| `duel.Duel` | il duello a turni: ordine per velocità, calcolo di danni/scudi/cure, scelte dell'avversario, cronaca |
| `activity.Activity` | **interfaccia**: un'attività settimanale (`isAvailableFor`, `perform`) |
| `activity.Training` / `RuneLesson` / `ElementLesson` | le tre attività |
| `trial.EquinoxTrial` | i cinque guardiani delle Prove; il quinto si adatta all'elemento dello studente |

## controller
| Classe | Responsabilità |
|---|---|
| `GameController` | crea lo studente, svolge attività, avvia e chiude duelli e Prove, fa avanzare il calendario, salva e riprende la partita. Non espone oggetti modificabili (anno, libro), così le regole non si possono aggirare |

## persistence
Vedi [[Persistenza]]: `GameRepository` (interfaccia), `FileGameRepository`, `InMemoryGameRepository`,
`SavedGame`, `PersistenceException`.

## view.javafx
| Classe | Responsabilità |
|---|---|
| `AcademyApp` | crea finestra e controller, sceglie le implementazioni concrete, passa da una schermata all'altra |
| `MainMenuView` | menu principale |
| `NewStudentView` | iscrizione (nome e affinità, con anteprima delle statistiche) |
| `HomeView` | schermata principale: scheda dello studente, settimana, attività, duello, guardiano |
| `StudentSheetView` | scheda dello studente (solo lettura) |
| `DuelView` | duello: barre di vita e mana, cronaca colorata, un pulsante per incantesimo |
| `GuideView` | guida con regole e bilanciamento letti dal codice |
| `EndView` | schermata del diploma |
| `ElementStyle` | simbolo e colore di ogni elemento (aspetto grafico, quindi nella vista) |
| `academy.css` | il tema grafico: le schermate usano solo nomi di classi CSS |

`Main` avvia l'applicazione JavaFX (è separato da `AcademyApp` per evitare l'errore "JavaFX runtime
components are missing").

## Principi seguiti
* **SRP**: ogni classe ha un solo motivo per cambiare (es. `Element` non sa chi batte chi:
  è una regola, quindi sta in `ElementWheel`).
* **Open/Closed**: affinità, rune, avversari e attività si aggiungono senza modificare le classi
  esistenti (vedi [[Meccanismi di estensione|Meccanismi-di-estensione]]).
* **Dependency Inversion**: duello, controller e salvataggio dipendono da interfacce
  (`ElementalRule`, `Activity`, `GameRepository`); le implementazioni concrete si scelgono solo in
  `AcademyApp`.
* **Incapsulamento**: campi privati, liste restituite come copie non modificabili, nessun oggetto
  interno esposto (lo studente non dà fuori il libro né la progressione).
* **Dati calcolati, non duplicati**: statistiche e incantesimi si ricavano dagli altri dati, quindi
  non possono mai essere incoerenti.

## Test
19 classi di test JUnit 5 coprono modello, motore, controller e persistenza (oltre 120 test).
`./gradlew build` li esegue tutti.
