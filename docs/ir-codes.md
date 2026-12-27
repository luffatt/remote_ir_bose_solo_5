# Note tecniche — codici IR Bose Solo 5

Queste note documentano come sono stati costruiti i frame contenuti in
[`remotes/bose_solo5.irplus`](../remotes/bose_solo5.irplus).

## Protocollo

- **Protocollo:** NEC esteso (NECext / NEC1), 38 kHz.
- **Indirizzo:** `0xA0BA` (16 bit).
- **Byte trasmessi in aria, LSB-first:** `BA A0 <comando> <~comando>`.
- **Portante:** 38 kHz.
- **Header:** 9000 µs mark + 4500 µs space.
- **Bit 0:** 560 µs mark + 560 µs space.
- **Bit 1:** 560 µs mark + 1690 µs space.
- **Stop:** 560 µs mark.
- **Gap tra frame:** 40000 µs.

L'indirizzo `BA A0` e i comandi riportati in tabella provengono dalla cattura
Flipper-IRDB del telecomando originale del Solo 5.

## Tabella dei comandi

I byte sono nell'ordine in cui vengono trasmessi (LSB-first). Il quarto byte è
il complemento del terzo.

| Tasto | Byte trasmessi |
| --- | --- |
| Power | `BA A0 4C B3` |
| Volume + | `BA A0 03 FC` |
| Volume − | `BA A0 02 FD` |
| Mute | `BA A0 01 FE` |
| Bass | `BA A0 82 7D` |
| AUX | `BA A0 0D F2` |
| Bluetooth | `BA A0 81 7E` |
| Play/Pause | `BA A0 55 AA` |
| Next | `BA A0 5A A5` |
| Prev | `BA A0 59 A6` |
| Stop | `BA A0 1A E5` |

## Perché il file usa frame RAW

Il formato RAW di irplus contiene direttamente la sequenza di tempi mark/space
di ogni frame. In questo modo il segnale non dipende dall'interpretazione dei
parametri NEC dell'app.

Per ogni tasto il frame viene generato così:

```text
[9000, 4500]
per ogni bit dei 4 byte (LSB-first):
    [560, 1690] se il bit è 1
    [560, 560]  se il bit è 0
[560]  # stop mark
```

I test con il formato NEC1 dichiarativo di irplus non hanno dato il risultato
sperato:

- `bits="32"` / `pre-bits="32"` non hanno prodotto alcun effetto sulla soundbar;
- la variante con `bits="16"` / `pre-bits="16"` non è stata verificata con esito
  positivo sul campo.

Per questo il telecomando pubblicato contiene esclusivamente frame RAW.

## Comportamento del tasto Bluetooth

Nel test sul campo:

- un tocco fa entrare la soundbar in modalità di associazione;
- un secondo tocco ravvicinato la toglie dalla modalità;
- con due tocchi ravvicinati la soundbar è diventata visibile al telefono e
  l'accoppiamento è riuscito.

Il frame RAW del tasto Bluetooth è lo stesso usato per gli altri tasti; non è
stato incluso il tentativo di pressione prolungata (`BT HOLD`), perché non ha
prodotto effetti sulla soundbar durante i test.
