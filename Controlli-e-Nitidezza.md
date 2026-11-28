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

## Renderer Nitidezza WebGL (30 / 45 / 60 fps, solo In-Game)

Per evitare la lentezza dei filtri CSS/SVG su Smart TV, l'app renderizza lo stream in partita attraverso un leggero shader **WebGL `1920×1080` a 5-tap in precisione `mediump` (FP16)** con controllo del frame rate (*frame pacing* tramite `requestVideoFrameCallback`).

La preferenza viene salvata localmente (`SharedPreferences`) e può essere cambiata al volo dal telecomando (**Indietro lungo ~0.5s** oppure **MENU / INFO / BLU**):

| Livello | Etichetta Toast | Comportamento |
| :--- | :--- | :--- |
| **0** | `Filtro video: Nativo 60fps (Senza Filtro)` | WebGL spento: overlay hardware puro 60 fps + SDP H.264 High Profile 20 Mbps |
| **1 (Default)** | `Filtro video: WebGL Nitido 30fps (Via di mezzo)` | **30 fps costanti (`32ms` pacing)** + nitidezza WebGL 5-tap: dimezza il carico GPU eliminando gli scatti |
| **2** | `Filtro video: WebGL Nitido 45fps (Bilanciato)` | **45 fps (`21ms` pacing)** + nitidezza WebGL 5-tap |
| **3** | `Filtro video: WebGL Nitido 60fps (Max)` | **60 fps pieni** + nitidezza WebGL 5-tap |
