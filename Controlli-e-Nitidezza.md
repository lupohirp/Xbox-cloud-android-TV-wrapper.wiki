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

## Filtro Nitidezza Clarity Boost (solo In-Game)

Per ridurre l'effetto morbido/"burroso" tipico della compressione video WebRTC sugli schermi 4K di grandi dimensioni, l'app applica via GPU un filtro SVG `<feConvolveMatrix>` combinato a una leggera regolazione di contrasto e saturazione **esclusivamente sull'elemento `<video>` durante il gioco** (i menu della libreria restano nativi e nitidi).

La preferenza viene salvata localmente (`SharedPreferences`) e applicata automaticamente a ogni avvio.

| Livello | Etichetta Toast | Comportamento |
| :--- | :--- | :--- |
| **0** | `Nitidezza: Disattivata` | Nessun filtro applicato allo stream video |
| **1** | `Nitidezza: Leggera` | Affilatura leggera (`contrast(1.03) saturate(1.04)`) |
| **2 (Default)** | `Nitidezza: Media` | Bilanciamento consigliato per TV 4K (`contrast(1.05) saturate(1.06)`) |
| **3** | `Nitidezza: Forte` | Massima definizione dei contorni (`contrast(1.08) saturate(1.08)`) |
