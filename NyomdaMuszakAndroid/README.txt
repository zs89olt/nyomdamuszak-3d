NYOMDAMŰSZAK 3D – ANDROID PROJEKT V2

A játék Android Studio WebView alkalmazásként fut, fekvő tájolással.
V2 funkciók: papírelakadás, hibaelhárítás, vészstop, festékadagolás, nyomatellenőrzés és magyar beszéd.

APK készítése Android Studio-ban:
1. Nyisd meg ezt a projektmappát.
2. Várd meg a Gradle szinkronizálását.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Az APK az app/build/outputs/apk/debug/app-debug.apk helyen lesz.

Automatikus buildhez a .github/workflows/build-apk.yml GitHub Actions workflow használható.
A Three.js könyvtár CDN-ről töltődik, ezért internetkapcsolat szükséges.
