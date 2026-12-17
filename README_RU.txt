POLYGON SANDBOX MOBILE — Android project

Это исходный Android-проект-обёртка для HTML-прототипа.
Готового APK в архиве нет: APK нужно собрать в Android Studio.

Сборка:
1. Установите Android Studio на ПК.
2. Распакуйте архив.
3. Откройте папку PolygonSandboxAndroid через Android Studio.
4. Дождитесь Gradle Sync. Потребуется интернет для загрузки Android Gradle Plugin.
5. Выберите Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK обычно появится в app/build/outputs/apk/debug/app-debug.apk.

Примечания:
- Приложение запускается в горизонтальной ориентации.
- Для 3D-сцены требуется интернет, так как Three.js загружается с CDN.
- Это ранний прототип, не официальный порт оригинальной игры.
- Для сборки нужен JDK, совместимый с Android Gradle Plugin 8.7 (обычно JDK 17).
