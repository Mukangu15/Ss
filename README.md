# Sentinel — Plateforme OSINT de Cyber-Renseignement

Application Android (Kotlin / Jetpack Compose / Material 3) de renseignement légal basé exclusivement sur des sources publiques (OSINT passif) :

- **Cartographie de surface d'attaque & sous-domaines** (`crt.sh`, `dns.google`)
- **Détection passive de technologies & analyse HTTP/TLS**
- **Surveillance de dépôts publics** (`api.github.com` métadonnées)
- **Analyse IA & priorisation des risques** via **Firebase AI Logic**
- **Authentification Google (Credential Manager), historique & alertes** sur **Cloud Firestore**
- **Export de rapport PDF** natif

## Prérequis de build (local & GitHub Actions)

Le projet utilise une configuration de signature debug alignée avec l'empreinte SHA-1 Firebase (`debug.keystore.base64`).

### Build local

```bash
base64 -d debug.keystore.base64 > debug.keystore
./gradlew assembleDebug
```

### Build automatique GitHub Actions

Le workflow `.github/workflows/android-build.yml` restaure automatiquement `debug.keystore` depuis `debug.keystore.base64`, compile l'APK debug (`assembleDebug`), exécute les tests unitaires JVM et publie `sentinel-debug-apk` en artefact.

Si `app/google-services.json` n'est pas poussé dans le dépôt GitHub, ajoutez son contenu dans un secret GitHub Actions nommé `GOOGLE_SERVICES_JSON` (Settings → Secrets and variables → Actions) pour que l'APK généré sur GitHub dispose de la configuration Firebase complète.

## Cadre légal

Sentinel utilise uniquement des données publiques accessibles sans authentification ni contournement de sécurité, dans le respect des CGU des sources et de la vie privée.
