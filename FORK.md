# Рабочая площадка форка

Это форк [andstatus/todoagenda](https://github.com/andstatus/todoagenda) для проверки изменений
до того, как они попадут в апстрим, и для сборок на свои устройства.

## Ветки

| ветка | назначение |
|---|---|
| `next` | основная ветка форка: сюда попадают изменения, которые уже проверены на устройстве |
| `fix-210-widget-clicks` | PR [#212](https://github.com/andstatus/todoagenda/pull/212) — фикс Android 17 BAL + резолва календарных интентов |

Правило: то, что идёт в апстрим, живёт в отдельной ветке и оформляется PR, а не правится вживую
в `next`.

## Сборки

Каждый push в `next` собирает APK и публикует их в pre-release
[`next-build`](https://github.com/mxshooter/todoagenda/releases/tag/next-build):

* `todoagenda-next-<sha>.apk` — тот же application id `org.andstatus.todoagenda`, ставится поверх
  сборки с той же (debug) подписью;
* `todoagenda-next-sidebyside-<sha>.apk` — application id `org.andstatus.todoagenda.next`, ставится
  рядом с официальной версией; виджеты у него свои.

На ColorOS стриминговая установка (`adb install`, по умолчанию) возвращает
`Failure [-99]` — установку перехватывает `com.oplus.appdetail`. Работает:

```bash
adb install --no-streaming -r -t todoagenda-next-sidebyside-<sha>.apk
```

Официальная версия подписана другим ключом, поэтому поверх неё debug-сборка не устанавливается:
нужно сначала удалить приложение (настройки виджетов при этом теряются) либо использовать
side-by-side сборку.

Те же APK лежат в артефактах workflow (`apk-<sha>`), включая прогоны на PR внутри форка.

## Локальная сборка

```bash
./gradlew :app:assembleDebug                                   # обычный APK
./gradlew :app:assembleDebug -PtodoagendaAppIdSuffix=.next      # ставится рядом с официальным
```

Нужны JDK 21 и Android SDK: `platforms;android-37.0`, `build-tools;37.0.0`
(канал canary: `sdkmanager --channel=3`).

## Состояние CI

* `assembleDebug` — обязательный шаг;
* `testDebugUnitTest` — запускается, но не блокирует сборку: 3 теста в `io.vavr.control.TryTest`
  падают и на чистом апстриме (проверено на `d796f36`). Когда это починится, `continue-on-error`
  надо убрать.

## Что ещё стоит сделать здесь

* ночная сборка с эмулятором (`connectedDebugAndroidTest`) — большинство тестов проекта
  инструментальные;
* сборка с `lint` и отчётом о предупреждениях;
* шаблоны issue/PR и `CONTRIBUTING.md` — сначала как PR в апстрим, а не в форк.
