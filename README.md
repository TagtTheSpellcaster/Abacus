# Abacus

![Versione](https://img.shields.io/badge/VERSIONE-1.1-b8860b)
![Machina](https://img.shields.io/badge/Machina%20N%C2%B0-022-8a6c42)
![Licenza codice](https://img.shields.io/badge/codice-GPL--3.0--or--later-blue)
![Licenza testi](https://img.shields.io/badge/testi-CC%20BY--SA%204.0-lightgrey)
![HTML5](https://img.shields.io/badge/HTML5-SVG-e34f26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Dipendenze](https://img.shields.io/badge/dipendenze-nessuna-brightgreen)
![File singolo](https://img.shields.io/badge/file-singolo-informational)

Storia e uso dell'abaco in un unico file HTML, Machina N° 022 della serie OFFICINA DEGLI ENIGMI. Pubblico Nessuna rete, nessun cookie; `localStorage` solo in `try/catch` (esercizi risolti).

[Puoi usarlo qui](https://tagtthespellcaster.github.io/Abacus/)

## Schede

1. **Presentazione**: tre schermate (che cos'è, la posizione fa il valore, perché ancora oggi).
2. **Storia**: sei schermate (primi strumenti, abaco romano, suanpan, soroban, schoty, Europa e oggi), con fonti.
3. **Dimostrazione**: 37 passi in sei parti, con riproduzione automatica: leggere un numero e sommare/sottrarre (soroban, complemento a 5 e a 10, prestito); **moltiplicare** 23 × 4 con addizioni ripetute e con scomposizione (abaco scolastico) e per prodotti parziali di posizione (soroban); **dividere** 17 ÷ 3 con sottrazioni ripetute, quoziente 5 resto 2 (abaco scolastico) e 72 ÷ 3 in colonna (soroban); infine lo stesso numero sul suanpan.
4. **Tipi**: scolastico, suanpan, soroban, schoty, altri (jupan, nepōhualtzintzin, Cranmer); ogni schermata ha il pulsante «Provalo».
5. **Esercitazione**: 9 esercizi con l'abaco accanto (scrivere un numero, leggerne uno, somma, sottrazione con prestito, 15 su un'asta di suanpan, riconoscere il modello, 34 × 3 sommando, 25 ÷ 4 togliendo con quoziente e resto, posizione di un prodotto parziale).
6. **Uso libero**: scheda unica con selettore del tipo. Scelta motivata: il numero sull'abaco resta uguale cambiando modello, quindi si confrontano i modelli sullo stesso valore; l'abaco è un solo componente condiviso con dimostrazione ed esercizi. Comandi: imposta un numero, azzera, valori delle aste, cifra di ogni asta.

## Modello

- Dieci aste per modello (fino a 10 cifre), unità a destra (verticali) o in basso (schoty). Il valore è la somma, su ogni asta, delle perline attive per il loro valore e per la potenza di dieci dell'asta; non è imposto che un'asta resti sotto 10, così si vedono i riporti.
- Scolastico: 10 perline da 1 (colorate per posizione), attive in alto. Suanpan: 2 da 5 + 5 da 1, attive verso la sbarra. Soroban: 1 da 5 + 4 da 1, attive verso la sbarra, punto sulla sbarra ogni tre aste. Schoty: 10 perline da 1 su fili orizzontali, attive a destra, due centrali di colore diverso.
- Una perlina toccata muove anche quelle fra lei e la sbarra (o il bordo di conteggio); un secondo tocco la rimette a posto. Trascinando una perlina verso o lontano dalla sbarra si ottiene lo stesso effetto.

## Moltiplicazione e divisione

- Abaco scolastico: la moltiplicazione è somma ripetuta (con riporto a 10 perline) o scomposizione per cifre; la divisione è sottrazione ripetuta con prestito, con quoziente (conteggio) e resto (quanto rimane).
- Soroban: disposizione a gruppi di aste, con i numeri in posizione fissa (moltiplicando · moltiplicatore · prodotto; divisore · quoziente · dividendo). Il prodotto di due cifre in posizione i e j ha valore 10^(i+j) e va sulla posizione i + j. Nella divisione si procede da sinistra: si stima la cifra del quoziente, la si scrive, si sottrae il prodotto parziale dal dividendo.
- È un metodo didattico semplificato: non è stato verificato che coincida con le procedure usate nelle scuole di soroban (che hanno varianti e dispongono i numeri in modo diverso) né con le fonti indicate nella richiesta (gli indirizzi web non sono stati consultati).
- L'esempio 72 ÷ 3 con «12 perline sull'asta delle unità» non è stato adottato: su un abaco scolastico con 10 perline per asta 12 perline non ci stanno. Qui il quoziente si scrive su aste separate.

## Semplificazioni dichiarate

- 10 aste per tutti i modelli (i modelli reali ne hanno di più, per esempio 13 o più sul soroban); decimali non rappresentati.
- Schoty senza il filo da quattro perline per i quarti di copeco; unità sul filo in basso (scelta nostra).
- Il modello scolastico è generico: non esiste uno standard.
- L'abaco romano è disegnato solo con le sette colonne intere, senza quelle delle frazioni.
- La tavola di conteggio nella scheda Storia è uno schema, non una riproduzione.

## Fonti

- Wikipedia, «Abacus», «Suanpan», «Soroban», «Roman abacus».
- Smithsonian National Museum of American History, «Tchoty, or Russian Abacus» (esemplare del 1958: due perline centrali blu per filo).

## Non verificato / punti discordanti

- Date di arrivo del soroban in Giappone (14° o metà 15° secolo, secondo la pagina) e del passaggio alla forma 1 + 4 (1891, 1930; la pagina «Suanpan» dice circa 1920): le fonti non concordano, e il testo lo dichiara.
- Abaco sumerico (2700–2300 a.C.): citato dalla fonte, presentato come ipotetico.
- Origine dello schoty (secolo e luogo): non verificata, non indicata.
- La spiegazione delle perline centrali dello schoty come aiuto a riconoscere i gruppi di cinque è nostra, non una fonte (indicato nel testo).
- Accessibilità da tastiera e con screen reader: le perline si azionano solo con mouse o tocco; non provato.
- Non provato su dispositivi touch reali, Safari e Firefox.

## Verifiche eseguite

Chromium (Playwright): nessun errore di script, nessuna richiesta di rete; nessuno scorrimento orizzontale a 390, 768, 1024, 1366 e 1920 px; nessuna schermata di testo tagliata su schermi larghi; i 37 passi della dimostrazione danno i valori attesi (compresi gli stati delle disposizioni a gruppi di aste); i 9 esercizi si risolvono con tocchi reali sulle perline e restano segnati dopo il ricaricamento; passaggio fra i quattro tipi con conservazione del numero.

## Licenze

- Codice: GPL-3.0-or-later (`SPDX-License-Identifier: GPL-3.0-or-later`).
- Testi didattici: CC BY-SA 4.0 (`CC-BY-SA-4.0`).
- Font incorporati (Cinzel, Cormorant Garamond, IM Fell English SC, Courier Prime): OFL-1.1.
- Espressione SPDX nel file: `GPL-3.0-or-later AND CC-BY-SA-4.0`.

Copyright (C) 2026 Alessandro Valli · Un progetto di Officina degli Enigmi
