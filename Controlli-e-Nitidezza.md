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

## Renderer WebGL2 AMD FidelityFX CAS (stile Better xCloud, solo In-Game)

Ispirato direttamente a `WebGL2Player` di **Better xCloud** (commit `ea4d19f`), l'app renderizza il gioco su un `<canvas>` **WebGL2** (`desynchronized: true`, `antialias: false`, triangolo fullscreen senza vertex buffer, upload texture `gl.RGB`, shader AMD FidelityFX **CAS** 5-tap + saturazione Rec.709) ridimensionando il `<video>` sottostante a **`1×1` pixel** su Android TV per evitare il doppio compositing 1080p sulla GPU.

La preferenza viene salvata localmente (`SharedPreferences`) e può essere cambiata al volo dal telecomando (**Indietro lungo ~0.5s** oppure **MENU / INFO / BLU**):

| Livello | Etichetta Toast | Comportamento |
| :--- | :--- | :--- |
| **0** | `Filtro video: Nativo 60fps (1080p-HQ Puro)` | WebGL2 spento: overlay hardware puro 60 fps + sessione `1080p-HQ` (`tizen`) + SDP 20 Mbps |
| **1 (Default)** | `Filtro video: WebGL2 CAS 60fps (Better xCloud)` | **60 fps** WebGL2 AMD CAS (`desynchronized`, `antialias: false`, video `1×1px`) |
| **2** | `Filtro video: WebGL2 CAS 45fps (Bilanciato)` | Stesso shader WebGL2 AMD CAS limitato a **45 fps** (`21ms` pacing) |
| **3** | `Filtro video: WebGL2 CAS 30fps (Fluido)` | Stesso shader WebGL2 AMD CAS limitato a **30 fps** (`32ms` pacing) |
