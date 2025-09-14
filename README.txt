
vedantclgprj1 - Flutter demo project
-----------------------------------

This is a ready-to-open Flutter project skeleton with 6 screens:
- Home, Gallery, About, Contact, Settings, Profile

Included:
- lib/main.dart (full app code)
- assets/dog.png (app image to be used as app icon / profile pic)
- pubspec.yaml configured with flutter_launcher_icons

How to build APK (on your machine):
1. Install Flutter SDK and ensure `flutter` command is on PATH.
2. Open a terminal in the project root (the folder containing pubspec.yaml).
3. Run:
   flutter pub get
4. (Optional) Generate launcher icons from assets/dog.png:
   flutter pub run flutter_launcher_icons:main
   This uses the flutter_icons section in pubspec.yaml to create Android/iOS icons.
5. Build release APK:
   flutter build apk --release
   The generated APK will be at build/app/outputs/flutter-apk/app-release.apk

To change the Android applicationId or package name:
- Edit android/app/src/main/AndroidManifest.xml and android/app/build.gradle (applicationId).
- Also change package name in android/app/src/main/kotlin or java files if present.

App name is set to "vedantclgprj1" in android/.../res/values/strings.xml and pubspec.yaml.

If you want me to make additional UI changes, I can modify the files here and re-provide an updated zip.

