# ZeroStudio Develop Document API Query

A mobile-first Android documentation browser for querying official Android, Java, and Kotlin API references.

## Current implementation

The first milestone creates the native Android application shell:

- Jetpack Compose and Material 3 host UI.
- A minimal top app bar; the rest of the screen is the documentation WebView.
- AndroidX WebKit dependency for compatibility APIs and future page integration.
- Initial page: https://developer.android.com
- JavaScript and DOM storage are enabled for the official documentation site.
- File/content access and mixed-content loading are disabled.
- Android system Back navigates the WebView history.

## Planned modules

- `application`: app entry point, Compose UI, WebView lifecycle and navigation.
- `library/document-core`: shared URL rules, DOM processing contracts, page profiles and search preservation.
- `library/android-api`: Android and AndroidX reference documentation profile.
- `library/java-doc`: Java API documentation profile.
- `library/kotlin-doc`: Kotlin API documentation profile.

The three documentation adapters will share `document-core`; they will not each own a separate WebView.

## DOM processing design

Page cleanup will be introduced as an opt-in, host-specific transformation layer. It must preserve the documentation site's search controls, navigation state, code samples, anchors, and dynamically rendered API content. Removing script elements after execution does not undo their effects, so the implementation will prefer targeted DOM/CSS cleanup after page readiness instead of indiscriminately deleting all scripts or stylesheets.

## Build

Open the repository in Android Studio with JDK 17 and an Android SDK containing API 36, then sync Gradle and run the `application` configuration.

If Gradle is installed locally, build with:

```bash
gradle :application:assembleDebug
```

A Gradle wrapper will be added as part of the build-tooling setup.
