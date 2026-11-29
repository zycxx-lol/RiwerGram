# EraGram (fork of Telegram for Android)

Форк официального клиента Telegram for Android (https://github.com/DrKLO/telegram),
распространяется под GPL-2.0 (см. LICENSE). Это не Telegram и не аффилировано с ним.

## Что изменено

- `applicationId`: `org.telegram.messenger` -> `org.erasoft` (gradle.properties)
- Название приложения: `EraGram` (AppName / AppNameBeta во всех локалях)
- Имена account type, intent-действий и MIME-типов контактов переведены на `org.erasoft`
  (чтобы не конфликтовать с установленным официальным Telegram)
- Учётные данные Telegram из исходников убраны (`APP_ID`, `APP_HASH`, SafetyNet, Play/Huawei URL)
- Удалён `TMessagesProj/config/release.keystore` (ключ подписи Telegram)
- Java-пакеты (`org.telegram.*`) и namespace не менялись: так проще слить обновления upstream

## Что нужно сделать до сборки

1. Свои `api_id` и `api_hash` с https://my.telegram.org -> `BuildVars.java`
2. Свой keystore и пароли -> `TMessagesProj_App/build.gradle` (signingConfigs)
3. Свой проект Firebase: заменить все `google-services.json` (сейчас стоят файлы Telegram)
4. Свои Google Auth client id и Huawei App ID (если нужны)
5. Строки «Telegram» в интерфейсе ещё не переименованы: переводить постепенно
6. Иконки и логотип — свои (иконки Telegram не трогались, но проверить лицензии ресурсов)

Условия Telegram API: сторонние клиенты обязаны использовать собственный api_id и не
выдавать себя за Telegram; на названии и логотипе Telegram не использовать.
