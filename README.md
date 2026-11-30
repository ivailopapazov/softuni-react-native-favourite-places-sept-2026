## System Path
%LOCALAPPDATA%\Android\Sdk\platform-tools
%LOCALAPPDATA%\Android\Sdk\emulator

## Links
https://play.google.com/console/signup
https://android.google.com/developerconsole/developers


## Build Commands

За Android използваме gradlew.bat от директорията android/. (xcodebuild za ios) 
`cd android`

Build Debug APK
Компилира приложението в debug режим.
Поддържа debugging и Fast Refresh чрез Metro.
Генерира APK файл, без да го инсталира на устройство.
`.\gradlew.bat assembleDebug`

Build Release APK
Компилира оптимизирана release версия на приложението.
JavaScript bundle-ът е включен в APK файла.
Приложението работи самостоятелно, без Metro.
Подходящо за директна инсталация и тестване.
`.\gradlew.bat assembleRelease`

Build Release AAB
Компилира оптимизирана release версия на приложението.
Вместо APK генерира Android App Bundle (AAB).
Предназначен основно за публикуване в Google Play.
Не може да се инсталира директно на Android устройство.
`.\gradlew.bat bundleRelease`

Build and Install Debug APK
Компилира debug версия и автоматично я инсталира
чрез ADB на свързаното устройство или емулатор.
Не стартира приложението или Metro.
`.\gradlew.bat installDebug`

Build and Install Release APK
Компилира release версия и автоматично я инсталира
чрез ADB на свързаното устройство или емулатор.
Приложението може да работи самостоятелно без Metro.
Не стартира автоматично приложението.
`.\gradlew.bat installRelease`

Clean Build Artifacts
Изтрива генерираните build файлове.
Не изтрива source code или native проекта.
`.\gradlew.bat clean`

List Available Gradle Tasks
Показва всички налични Gradle задачи.
`.\gradlew.bat tasks`

Install Release without build
`adb install -r app/build/outputs/apk/release/app-release.apk`
