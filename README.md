# Bose Solo 5 — Telecomando IR per Android (irplus)

Telecomando a infrarossi per la soundbar **Bose Solo 5**, pensato per smartphone Android con emettitore IR e per l'app **irplus**.

Nasce quando il telecomando originale è andato perso e i profili Bose di Mi Remote si sono rivelati insufficienti: accendono la soundbar e regolano il volume, ma non includono il comando **Bluetooth** necessario per accoppiare nuovi dispositivi. Il file in questo repository aggiunge quel comando e gli altri tasti principali.

> **Stato:** testato e funzionante su **Xiaomi Mi 10T Pro** con **irplus 1.10** e **Bose Solo 5**. Altre versioni di irplus e altri telefoni Android con IR possono funzionare, ma non sono stati verificati.

## Cosa contiene

- [`remotes/bose_solo5.irplus`](remotes/bose_solo5.irplus) — telecomando pronto da importare in irplus.
- 11 tasti in formato **RAW**: Power, Volume +, Volume −, Mute, Bass, AUX, Bluetooth, Play/Pause, Next, Prev, Stop.
- Un tasto **Bluetooth** che, nel test sul campo, ha fatto entrare la soundbar in modalità di associazione con due tocchi ravvicinati.

## Requisiti

- Uno smartphone Android con **emettitore a infrarossi** (IR blaster).
- L'app **irplus - Infrared Remote** installata.
- La soundbar **Bose Solo 5** accesa e con il sensore IR frontale non ostruito.

## Installazione

1. Scarica [`remotes/bose_solo5.irplus`](remotes/bose_solo5.irplus) sul telefono.
2. Apri **irplus** e importa il file (voce di importazione dei remoti `.irplus` / `.xml`).
3. Seleziona il telecomando **Bose Solo 5 RAW**.
4. Punta il bordo superiore del telefono verso la soundbar, a 1–2 metri, e prova **Power**, **Vol +** e **Mute**.

## Accoppiamento Bluetooth

Il Bluetooth del Solo 5 si attiva solo dalla modalità di associazione:

1. Elimina eventuali voci **Bose Solo 5 system** già presenti in telefono e PC.
2. Spegni il Bluetooth del PC e degli altri dispositivi vicini.
3. Apri il telecomando **Bose Solo 5 RAW** e premi **Bluetooth**. Il LED Bluetooth sulla soundbar deve lampeggiare: nel test è stato necessario **premere due volte** il tasto.
4. Dal telefono, avvia la ricerca Bluetooth e seleziona **Bose Solo 5 system**.
5. Per associare il PC, spegni prima il Bluetooth del telefono e ripeti la procedura di associazione dalla soundbar.

Note:

- Un tocco ripetuto del tasto **Bluetooth** fa entrare e uscire la soundbar dalla modalità di associazione.
- Il nome **Bose Solo 5 system** è fisso nel firmware: non può essere cambiato sulla soundbar. Si può però rinominare l'etichetta locale del dispositivo su telefono o PC.
- La porta **USB Service** serve solo per gli aggiornamenti firmware: non è una porta di controllo.

## Perché non Mi Remote e perché RAW

- In Mi Remote, i due profili Bose disponibili nella categoria **Ricevitore A/V** hanno lo stesso layout e non contengono il tasto Bluetooth.
- I file sperimentali in formato NEC1 con `bits="32"` non hanno prodotto alcun effetto; la variante con `bits="16"` non è stata verificata con successo sul campo.
- I frame **RAW** generati dai codici NEC del Solo 5 sono invece risultati affidabili e sono l'unico formato incluso nel telecomando pubblicato.

Dettagli tecnici, timing e tabella dei codici: [`docs/ir-codes.md`](docs/ir-codes.md).

## Struttura del repository

```text
remote_ir_bose_solo_5/
├── README.md
├── docs/
│   └── ir-codes.md
└── remotes/
    └── bose_solo5.irplus
```

## Problemi comuni

| Sintomo | Cosa verificare |
| --- | --- |
| Nessuna reazione dalla soundbar | Usa il remote **Bose Solo 5 RAW**, non i profili Mi Remote; punta il bordo superiore del telefono verso il sensore frontale; rimuovi la custodia. |
| Volume e Power funzionano, Bluetooth no | Premi **Bluetooth** due volte ravvicinate e avvia subito la ricerca dal telefono. |
| La soundbar compare e sparisce | Non è più in modalità di associazione: ripeti la pressione del tasto Bluetooth e cerca entro pochi secondi. |
| Compare un errore di PIN | Di solito è un accoppiamento vecchio rimasto in memoria: elimina la voce dal telefono e dal PC, riavvia il telefono e ripeti. |
| Il PC non trova la soundbar | Spegni il Bluetooth del telefono e ripeti l'associazione dal PC. |

## Crediti

- Codici IR del Bose Solo 5 ricavati dalla raccolta [Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB/blob/main/SoundBars/Bose/Bose_Solo_5.ir) (CC0-1.0).
- [irplus - Infrared Remote](https://play.google.com/store/apps/details?id=net.binarymode.android.irplus), di binarymode.
- Manuale utente Bose Solo 5 per la procedura di associazione Bluetooth.
