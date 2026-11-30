# Controlli e Impostazioni Stream (stile Better xCloud)

## Supporto Gamepad API (`navigator.getGamepads()`)

* **Focus continuo sulla WebView:** l'app mantiene il focus attivo su `WebView` (`onCreate`, `onResume`, `onWindowFocusChanged`, `onPageFinished` e su ogni input di tasti o stick analogici/grilletti L2-R2).
* **Protezione tasto B del controller:** in `dispatchKeyEvent` il tasto `KEYCODE_BACK` proveniente da `SOURCE_GAMEPAD`, `SOURCE_JOYSTICK` o marcato con `KeyEvent.FLAG_FALLBACK` viene intercettato e consumato, evitando che il tasto **B** esca dal gioco o torni indietro nella navigazione.
* **Riconnessione Bluetooth senza caduta dello stream:** il manifest dichiara `android:configChanges="orientation|screenSize|screenLayout|keyboardHidden|keyboard|navigation|uiMode"`, impedendo il riavvio dell'Activity quando accendi, spegni o ricolleghi un controller Bluetooth durante una partita.

---

## Telecomando TV e Apertura Menu Impostazioni

| Input | Azione |
| :--- | :--- |
| **Indietro (pressione breve)** | Se il menu impostazioni è aperto, **lo chiude**. Altrimenti torna alla pagina precedente nella WebView (o doppia pressione entro 2s per uscire dall'app) |
| **Indietro (pressione prolungata ~0.5s)** | **Apre / Chiude il menu Impostazioni Stream (Better xCloud)** |
| **MENU / INFO / SETTINGS / BLU** | **Apre / Chiude il menu Impostazioni Stream** |
| **Pulsante `⚙️ Impostazioni` (in alto a destra)** | Apre il menu Impostazioni Stream nella libreria giochi |
| **Nel menu Impostazioni** | Frecce / D-Pad (o stick/D-pad controller + **A**): seleziona e modifica valori; **Indietro / B**: chiude |

---

## Le 11 opzioni del Menu Impostazioni Stream

Tutte le scelte vengono salvate in `localStorage` (`xbox_tv_bx_settings_v1`): le opzioni visive si applicano **in tempo reale** senza chiudere la partita; quelle marcate *(Richiede Ricarica)* richiedono **🔄 Salva e Ricarica Stream**.

| Opzione | Valori | Default | Effetto |
| :--- | :--- | :--- | :--- |
| **Player Video** | `Video (Default)` · `WebGL2 CAS (Compatibile TV)` · `WebGL2 CAS (Desync)` | `Video (Default)` | Sceglie tra decodifica `<video>` HTML5 nativa (con filtro SVG USM) o rendering su `<canvas>` WebGL2 AMD FidelityFX CAS |
| **Nitidezza Clarity Boost** | `0 (Off)` .. `10` | `2` | Affilatura live (SVG Unsharp Mask in modalità `Video`, AMD CAS in `WebGL2`) |
| **Limite FPS (solo WebGL2)** | `60 fps` · `45 fps` · `30 fps` | `60 fps` | Limita la frequenza di disegno del `<canvas>` WebGL2 per alleggerire la GPU |
| **Contrasto** | `80%` .. `130%` (step `5%`) | `100%` | Regola il contrasto (`100%` = nessun filtro colore extra) |
| **Saturazione** | `80%` .. `130%` (step `5%`) | `100%` | Regola la saturazione dei colori |
| **Luminosità** | `80%` .. `130%` (step `5%`) | `100%` | Regola la luminosità dell'immagine |
| **Risoluzione Stream** *(Ricarica)* | `1080p (Default)` · `1080p-HQ (Tizen)` · `720p` | `1080p (Default)` | `Default` usa la negoziazione desktop standard (più compatibile); `1080p-HQ (Tizen)` forza il profilo `osName: "tizen"` |
| **Profilo Codec H.264** *(Ricarica)* | `Default (Originale)` · `High / Main (4d/64)` · `Standard (42e)` · `Low (420)` | `Default (Originale)` | Ordina i profili SDP H.264 negoziati con i server xCloud |
| **Bitrate Massimo** *(Ricarica)* | `Default (Auto)` · `20 / 15 / 12 / 10 / 8 Mbps` | `Default (Auto)` | Imposta `b=AS:` e `x-google-max-bitrate` nell'SDP video |
| **Statistiche Stream in alto** | `OFF` · `ON` | `OFF` | Mostra in alto la barra live (`RIS`, `FPS`, `BITRATE`, `DECODE ms`, `PING`) |
| **Velocizza Menu TV** | `ON` · `OFF` | `ON` | Disattiva `backdrop-filter`, sfondi dinamici pesanti e animazioni card nei menu |
