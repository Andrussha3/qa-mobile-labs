# Mobile QA Labs (Android)

![Android](https://img.shields.io/badge/Android-Testing-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-UI%20Automator-7F52FF?logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-Espresso-ED8B00?logo=openjdk&logoColor=white)

Учебные лабораторные проекты по автоматизации тестирования нативных Android-приложений с использованием **Espresso** и **UI Automator**.

> Основной комплексный проект по гибридному (ручному + автоматизированному) тестированию Android-приложения с тест-документацией и Allure-отчётами вынесен в отдельный репозиторий: [mobile_testing_hybrid](https://github.com/Andrussha3/mobile_testing_hybrid).

## Содержание

| № | Папка | Тема | Стек |
|---|---|---|---|
| 01 | [`01-android-tabbed-app-java`](./01-android-tabbed-app-java/) | Инструментальные UI-тесты Android-приложения с вкладками (`TabbedApplication`) | Java, AndroidX Test, Espresso, Gradle |
| 02 | [`02-android-uiautomator-kotlin`](./02-android-uiautomator-kotlin/) | Кросс-приложенческие UI-тесты (`ChangeTextTest`) и CI-конвейер | Kotlin, UI Automator, GitHub Actions |
| 03 | [`03-espresso-ui-tests`](./03-espresso-ui-tests/) | UI-тестирование навигации и элементов экрана в `SimpleAppForEspresso` | Java, Espresso, JUnit |

## Запуск инструментальных тестов

Подключите Android-эмулятор или физическое устройство (`adb devices`) и выполните из папки нужного проекта:

```bash
cd <папка-проекта>
./gradlew connectedAndroidTest
```
