# Risoluzione e Ottimizzazione TV

## Perché `Video (Default)` vs `WebGL2 Compatibile` vs `WebGL2 Desync`

Su alcuni SoC Android TV (incluso il **MediaTek `mt5896` + Mali-G52** del **Sony Bravia 3**), l'opzione `desynchronized: true` sul contesto WebGL2 può impedire il corretto compositing del buffer video, mostrando una **schermata bianca**.

Per questo l'app parte in modo sicuro su **`Video (Default)`** e ti permette di provare tutte e tre le modalità dal menu Impostazioni:

1. **`Video (Default)`**: usa il decoder hardware nativo su `<video>` (nessuna schermata bianca) abbinato alla formula SVG Unsharp Mask di Better xCloud (`Nitidezza 0–10`, default `2`). Se la TV lagga, porta `Nitidezza` a `0 (Off)` e lascia lavorare **Reality Creation** del televisore.
2. **`WebGL2 CAS (Compatibile TV)`**: usa lo shader **AMD FidelityFX CAS** di Better xCloud con **`desynchronized: false`** per evitare la schermata bianca su Sony Bravia / Android TV, con limite FPS regolabile (`60` / `45` / `30 fps`).
3. **`WebGL2 CAS (Desync)`**: usa `desynchronized: true` per testare se la propria versione di Android System WebView lo supporta senza schermata bianca.

---

## Negoziazione Stream (`Default` vs `1080p-HQ (Tizen)`)

Di default l'app invia i parametri desktop standard (`1080p (Default)` con User-Agent Windows Edge + Client Hints + `1920×1080`) e **non** mette mai in pausa i video pre-roll/splash di xCloud, garantendo l'avvio immediato della partita anche sugli account base non Ultimate.

Dal menu Impostazioni puoi comunque sperimentare `1080p-HQ (Tizen)`, `Profilo Codec H.264` (`High/Main`, `Standard`, `Low`) e `Bitrate Massimo` (`8–20 Mbps`), verificando subito i risultati reali tramite **Statistiche Stream in alto (`ON`)**.

---

## Modalità Menu vs. Modalità In-Game

* **Nei Menu (`Velocizza Menu TV = ON`):**
  * Il viewport viene impostato a `1280px` scalato allo schermo TV per avere testi e copertine leggibili dal divano.
  * Un CSS dedicato disabilita i `backdrop-filter`, nasconde gli sfondi dinamici fullscreen (`BackgroundImageAbsoluteContainer`) e le animazioni delle card/frecce/dropdown.
  * L'observer controlla solo `<head>`, i log console (`log`/`info`/`debug`) vengono silenziati e le chiamate a host di telemetria (`browser.events.data.microsoft.com`, `vortex.data.microsoft.com`, `clarity.ms`, ecc.) vengono bloccate nativamente in `shouldInterceptRequest` (`204 No Content`).
* **In-Game:** il viewport passa a `1920×1080` (scala intera 1:2 su pannelli 4K) sullo stream WebRTC reale.

---

## Consigli specifici per Sony Bravia 3 (Google TV 4K)

* **Modalità Immagine:** imposta **Gioco** dalle Impostazioni Rapide Sony per ridurre l'input lag al minimo.
* **Configurazione consigliata da provare nel menu app:**
  1. Prova **`WebGL2 CAS (Compatibile TV)`** a **`60 fps`** o **`30 fps`** con `Nitidezza = 2` (usa `desynchronized: false`, niente schermata bianca!).
  2. Oppure usa **`Video (Default)`** con `Nitidezza = 0 (Off)` + **Reality Creation** su **Manuale (`20–35`)** direttamente dal menu TV Sony per avere **60 fps puri** con zero carico sulla GPU WebView.
* **Apertura rapida impostazioni dal telecomando Bravia:** **tieni premuto Indietro per ~0.5 secondi** (oppure premi **`⚙️ Impostazioni`** nella libreria).
