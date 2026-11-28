# Build e Firma APK

## Specifiche tecniche

* **Package / Application ID:** `com.example.xboxtv`
* **SDK:** `minSdk = 31` (Android TV 12), `targetSdk = 35`, `compileSdk = 35`
* **Linguaggio & Toolchain:** Kotlin `2.0.21`, Android Gradle Plugin `8.7.3`, Gradle `8.9`, JDK `17`
* **Dipendenze principali:**
  * `androidx.core:core-ktx:1.15.0`
  * `androidx.appcompat:appcompat:1.7.0`
  * `androidx.webkit:webkit:1.12.1` (`DOCUMENT_START_SCRIPT`, `USER_AGENT_METADATA`)
* **Ottimizzazione Release:** `isMinifyEnabled = true` (R8) + `isShrinkResources = true`, con regola in `app/proguard-rules.pro` per preservare i metodi `@JavascriptInterface`.

---

## GitHub Actions & Firma Persistente

Il workflow [.github/workflows/build-apk.yml](https://github.com/lupohirp/Xbox-cloud-android-TV-wrapper/blob/main/.github/workflows/build-apk.yml) viene eseguito automaticamente su `push` in `main`, su tag `v*` o manualmente via `workflow_dispatch`:

1. Decodifica il keystore permanente dai GitHub Secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`).
2. Assegna `versionCode` dal numero di run CI (`GITHUB_RUN_NUMBER`) e `versionName = "1.0.<run>"`.
3. Esegue `gradle assembleRelease` firmando l'APK con il keystore di release.
4. Carica l'artifact `xbox-tv-webview-apk` e pubblica/aggiorna la GitHub Release (`latest` su `main`, oppure il tag `v*`) allegando `xbox-tv-webview.apk`.

---

## Build locale

Richiede Android SDK (API 35) e Gradle 8.9:

```bash
gradle assembleRelease
```

Se la variabile d'ambiente `KEYSTORE_FILE` non è impostata localmente, Gradle usa automaticamente il fallback `signingConfigs.getByName("debug")` per consentire test locali immediati; con `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` e `KEY_PASSWORD` esportate usa invece la firma release.
