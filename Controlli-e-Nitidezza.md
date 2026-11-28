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

Per offrire una **via di mezzo nitida senza il lag dei filtri pesanti**, l'app applica un filtro SVG `<feConvolveMatrix>` a **singolo passaggio** limitato esattamente alla superficie video (`x="0%" y="0%" width="100%" height="100%"`, senza passaggi extra di contrasto/saturazione concatenati) su viewport allineato a `1920×1080`.

La preferenza viene salvata localmente (`SharedPreferences`) e può essere cambiata al volo dal telecomando (**Indietro lungo ~0.5s** oppure **MENU / INFO / BLU**):

| Livello | Etichetta Toast | Comportamento e impatto GPU |
| :--- | :--- | :--- |
| **0** | `Filtro video: Disattivato (Overlay Puro)` | Nessun filtro CSS: overlay hardware puro 60 fps + H.264 High Profile + scala esatta 1:2 su 4K |
| **1 (Default)** | `Filtro video: Bilanciato (Nitidezza Fast)` | Convoluzione SVG leggera a singolo passaggio (`0.34`) su `1920×1080`: nitido e reattivo |
| **2** | `Filtro video: Nitidezza Media (Single-Pass)` | Convoluzione SVG media a singolo passaggio (`0.55`): maggiore definizione dei contorni |
| **3** | `Filtro video: Contrasto+ (No SVG)` | Solo `contrast(1.07) saturate(1.08)` CSS senza convoluzione SVG |
