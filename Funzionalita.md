# Funzionalità

## Percorso di gioco
1. **Menu principale**: *Continua* (se c'è un salvataggio), *Nuova partita*, *Esci*.
2. **Iscrizione**: il giocatore sceglie il nome e una delle quattro **affinità**, che fanno da
   "classe" del personaggio. Mentre sceglie vede descrizione e statistiche di partenza.
3. **Anni e settimane**: il percorso dura **5 anni**, ogni anno ha **5 settimane**. In ogni
   settimana si svolge **una sola** attività, poi la settimana passa.
4. **Prova dell'Equinozio**: a fine anno si affronta il guardiano dell'anno. Vincendo si passa
   all'anno successivo; perdendo si ripete l'anno (livello e incantesimi restano). Dopo il quinto
   guardiano lo studente si diploma.

## Lo studente
* **Statistiche**: vita, mana, potenza, difesa, velocità. Non sono salvate ma **calcolate**:
  base + bonus dell'affinità + crescita dell'affinità × (livello − 1).
* **Livelli**: per passare dal livello N al N+1 servono N × 100 punti esperienza.
* **Affinità**: Piromante (Fuoco, potenza), Idromante (Acqua, mana), Geomante (Terra, vita e
  difesa), Aeromante (Aria, velocità).

## La magia
* **Elementi**: Fuoco, Acqua, Terra, Aria (simboli alchemici ▲ ▼ ▽ △).
* **Rune**: Dardo (danno leggero), Lancia (danno forte, costa molto), Barriera (scudo),
  Sorgente (cura). Ogni runa ha effetto, potenza e costo in mana.
* **Incantesimi**: si ottengono combinando **ogni elemento conosciuto con ogni runa conosciuta**
  (es. Dardo + Fuoco = "Dardo di Fuoco"). Lo studente parte con il suo elemento e due rune.

## Attività settimanali
| Attività | Effetto |
|---|---|
| Allenamento | +30 esperienza, sempre disponibile |
| Lezione di rune | impara la prima runa che non conosce |
| Lezione di elementi | impara il primo elemento che non conosce |
| Duello | sfida un avversario: se vince guadagna la sua esperienza |

## Duelli a turni
* A ogni turno il giocatore lancia un incantesimo o si **concentra** (+15 mana).
* Agisce per primo chi è più veloce.
* **Danni** = (potenza runa + potenza di chi lancia) × vantaggio elementale × bonus affinità
  (× 1,2 se l'incantesimo è del proprio elemento) − metà della difesa del bersaglio; minimo 1.
* **Ruota degli elementi**: Fuoco batte Aria, Aria batte Terra, Terra batte Acqua, Acqua batte
  Fuoco (× 1,5; al contrario × 0,75). Fuoco–Terra e Acqua–Aria sono neutri.
* **Scudo** = potenza runa + metà difesa, assorbe solo il colpo successivo.
  **Cura** = potenza runa + metà potenza.
* L'avversario sceglie da solo: se è ferito si cura, altrimenti usa l'attacco più forte che può
  permettersi, altrimenti si protegge o si concentra.
* Vita e mana persi in un duello non restano allo studente: lo stato del duello è separato.

## Guardiani
| Anno | Guardiano | Elemento | Caratteristica |
|---|---|---|---|
| 1 | Guardiano della Soglia | Terra | resistente ma lento |
| 2 | Guardiana delle Maree | Acqua | si cura |
| 3 | Guardiano della Fornace | Fuoco | colpisce fortissimo |
| 4 | Guardiana dei Venti | Aria | velocissima |
| 5 | Guardiano dell'Equinozio | opposto a quello dello studente | conosce tutte le rune |

## Altro
* **Guida** nel gioco: spiega regole e numeri leggendoli direttamente dal codice.
* **Tema grafico** in un foglio di stile CSS, con colori e simboli per ogni elemento.
* **Salvataggio automatico** dopo ogni settimana (vedi [[Persistenza]]).
