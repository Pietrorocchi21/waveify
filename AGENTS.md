# Waveify — Istruzioni per Codex

## Scopo
Waveify è un player musicale multipiattaforma Flutter, con approccio local-first. Il backend è opzionale: in assenza di configurazione API l'app deve restare utilizzabile in modalità locale/offline, senza dipendere da localhost.

## Stack verificato
Le versioni vincolanti sono quelle dichiarate in `pubspec.yaml` e nel lockfile. Al momento il manifest dichiara:
- Flutter: `>=3.47.9 <4.0.0`
- Dart: `^3.13.7`
- State management: Riverpod 2.6.x
- Routing: go_router 14.6.x
- Networking: Dio 5.7.x
- Audio: just_audio, just_audio_media_kit, media_kit, audio_service, audio_session
- Storage: shared_preferences, flutter_secure_storage, path_provider
- Backend/sync: Supabase Flutter 2.18.x
- Desktop: window_manager, screen_retriever, bitsdojo_window, auto_updater
- Shader: flutter_shaders

Non reintrodurre versioni precedenti (Flutter 3.24 / Dart 3.5): erano indicazioni obsolete. In caso di conflitto, fanno fede `pubspec.yaml`, `pubspec.lock` e i workflow CI presenti nel repository.

## Prima di modificare
1. Leggere `README.md`, `pubspec.yaml`, `analysis_options.yaml` e i workflow in `.github/workflows/`.
2. Ispezionare il codice realmente presente prima di assumere nomi di cartelle, feature o servizi.
3. Non inventare endpoint, tabelle Supabase, variabili o funzionalità non presenti nel codice.
4. Mantenere l'architettura e le convenzioni già adottate, evitando refactor ampi non richiesti.

## Setup e verifica
```bash
flutter --version
dart --version
flutter doctor -v
flutter pub get
dart format --set-exit-if-changed .
flutter analyze
flutter test
```

Per eseguire su un target disponibile:
```bash
flutter run -d <device>
```

Build:
```bash
flutter build apk --release
flutter build appbundle --release
flutter build web --release
flutter build windows --release
flutter build macos --release
flutter build linux --release
flutter build ios --release
```

iOS richiede macOS e Xcode. Le build desktop richiedono i toolchain nativi della piattaforma; su Windows, verificare Visual Studio con il workload Desktop development with C++.

## Configurazione
Variabili documentate dal README:
- `API_URL`: URL base backend opzionale. Se vuota, mantenere la modalità locale/offline.
- `COVERS_PROXY_URL`: proxy/CDN copertine opzionale.
- `CLIENT_VERSION`: versione client inviata nelle richieste.
- `UPDATE_FEED_URL`: feed updater desktop.

Usare `--dart-define` o il meccanismo già presente nel progetto. Non inserire mai segreti reali in Git. Non assumere che una variabile sia necessaria se il codice non la legge.

## Regole di implementazione
- Preservare la riproduzione locale e la gestione della coda anche senza backend.
- Gestire correttamente lifecycle, audio in background, interruzioni e dispositivi esterni.
- Non scaricare, aggirare DRM o redistribuire contenuti protetti; usare solo fonti e media che l'utente è autorizzato a utilizzare.
- Gestire gli errori di rete senza bloccare le funzioni locali.
- Mantenere accessibili controlli, stati di caricamento, errori e schermate vuote.
- Non compromettere deep link, updater desktop o integrazioni native quando si modifica routing/configurazione.

## Sicurezza
Non committare:
- `.env` reali, token, password o chiavi private;
- chiavi Supabase service-role o credenziali amministrative;
- certificati, file `.pem` / `.key`, dump di database o dati personali;
- output di build, cache o file generati non versionati dal progetto.

Non stampare segreti nei log. Non disabilitare controlli di sicurezza per far passare test o build.

## Git e qualità
- Usare branch dedicati per modifiche non banali.
- Preferire commit Conventional Commits (es. `fix(audio): handle playback interruption`).
- Prima di dichiarare completato un lavoro, eseguire almeno format, analyze e test pertinenti.
- Se un comando non può essere eseguito nell'ambiente disponibile, dichiararlo esplicitamente; non affermare che la build è riuscita senza averla eseguita.

## Documentazione
Aggiornare README o documentazione quando cambiano setup, configurazione, piattaforme supportate o comportamento utente. Distinguere sempre tra funzionalità implementate, parziali e pianificate.
