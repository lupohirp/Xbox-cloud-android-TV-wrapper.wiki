# Controlli e Nitidezza (Clarity Boost)

## Supporto Gamepad API (`navigator.getGamepads()`)

* **Focus continuo sulla WebView:** l'app mantiene il focus attivo su `WebView` (`onCreate`, `onResume`, `onWindowFocusChanged`, `onPageFinished` e su ogni input di tasti o stick analogici/grilletti L2-R2).
* **Protezione tasto B del controller:** in `dispatchKeyEvent` il tasto `KEYCODE_BACK` proveniente da `SOURCE_GAMEPAD`, `SOURCE_JOYSTICK` o marcato con `KeyEvent.FLAG_FALLBACK` viene intercettato e consumato, evitando che il tasto **B** esca dal gioco o torni indietro nella navigazione.
* **Riconnessione Bluetooth senza caduta dello stream:** il manifest dichiara `android:configChanges="orientation|screenSize|screenLayout|keyboardHidden|keyboard|navigation|uiMode"`, impedendo il riavvio dell'Activity quando accendi, spegni o ricolleghi un controller Bluetooth durante una partita.

---

## Telecomando TV

| Tasto Telecomando | Azione |
| :--- | :--- |
| **Frecce / OK** | Navigazione UI e menu |
| **Indietro (pressione breve)** | Torna alla pagina precedente nella WebView; se non c'è cronologia, mostra un Toast e richiede una **seconda pressione entro 2 secondi** per uscire dall'app |
| **Indietro (pressione prolungata ~0.5s)** | Cambia il livello del filtro nitidezza **Clarity Boost** |
| **MENU / INFO / SETTINGS / BLU** | Cambia il livello del filtro nitidezza **Clarity Boost** (sui telecomandi in cui il tasto è inoltrato all'app) |

---

## Filtro Video Clarity Boost (solo In-Game)

Per evitare cali di frame rate o lag sulla GPU della Smart TV, il filtro parte su **Disattivato (Zero Lag)** così Chromium mantiene l'overlay video hardware zero-copy a 60 fps pieni. Se desideri più contrasto o definizione (a seconda della potenza della GPU della TV), puoi cambiare preset al volo dal telecomando:

La preferenza viene salvata localmente (`SharedPreferences`) e applicata automaticamente a ogni avvio.

| Livello | Etichetta Toast | Comportamento e impatto GPU |
| :--- | :--- | :--- |
| **0 (Default)** | `Filtro video: Disattivato (Zero Lag)` | Nessun filtro CSS: mantiene l'overlay hardware zero-copy a 60 fps senza lag |
| **1** | `Filtro video: Contrasto+ (Leggero)` | Solo `contrast(1.07) saturate(1.08)` senza convoluzione SVG: immagine più viva con impatto minimo |
| **2** | `Filtro video: Nitidezza Leggera (GPU)` | Filtro SVG `<feConvolveMatrix>` leggero + contrasto/saturazione (più pesante sulla GPU) |
| **3** | `Filtro video: Nitidezza Media (GPU)` | Filtro SVG `<feConvolveMatrix>` medio + contrasto/saturazione (massima nitidezza software/GPU) |
