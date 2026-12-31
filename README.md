<div align="center">

<a href="https://github.com/oviron/lumen-webos"><img src="https://raw.githubusercontent.com/oviron/oviron/main/brand/banner-lumen-webos.jpg" alt="Lumen: спокойный главный экран для телевизоров LG с root" width="100%"></a>

**Русский** · [English](README.en.md)

<p>
  <a href="https://github.com/oviron/lumen-webos/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/lumen-webos?style=flat-square&color=FFB45A" alt="Последний релиз"></a>
  <a href="https://github.com/oviron/lumen-webos/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/lumen-webos/release.yml?style=flat-square&label=build" alt="Состояние сборки"></a>
  <img src="https://img.shields.io/badge/webOS_6%2B-root-162B3D?style=flat-square" alt="webOS 6 и новее, нужен root">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2B6CB0?style=flat-square" alt="Лицензия MIT"></a>
</p>

</div>

# Lumen: русский интерфейс

Форк [ammar027/lumen-webos](https://github.com/ammar027/lumen-webos) с полным русским
переводом. Lumen заменяет главный экран LG webOS: приложения, источники сигнала, часы, обои,
пункт управления и заставки. Нужны webOS 6+ (Chromium 79+), root и Homebrew Channel.

**Статус:** поддерживаемый форк. Русский перевод уже принят в исходный Lumen; здесь -
сборка, где русский включён сразу, с прокруткой длинных подписей и ускоренной навигацией
пульта, которые туда [предложены](https://github.com/ammar027/lumen-webos/pulls?q=is%3Apr+author%3Aoviron).
Что менялось, записано в [CHANGELOG.md](CHANGELOG.md).

![Главный экран: дата и погода слева вверху, панель приложений внизу](docs/screenshots/home.jpg)

| Пункт управления | Настройки |
|---|---|
| ![Пункт управления: звук, картинка, тема, таймер сна, подсветка](docs/screenshots/control-center.jpg) | ![Настройки по разделам](docs/screenshots/settings.jpg) |

Снимки взяты из исходного Lumen, поэтому подписи на них английские. Логотипов сторонних
приложений в публичной сборке нет: приложения без значка получают простую плитку.

Переведены меню, все описания настроек, первоначальная настройка, подсказки пульта,
сообщения об ошибках, режим ожидания, погода, страны и города, названия и подписи
изображений и видеообоев. Русская локаль применяется к датам и предпросмотру часов;
неделя в календаре начинается с понедельника. Формы минут и секунд учитывают число.
Названия сторонних приложений, языков и пользовательских альбомов сохраняются.

Русский выбран по умолчанию при новой установке. После обновления существующего
Lumen выберите **Настройки > Язык и формат времени > Язык > Русский**. Другие языки
доступны. ID приложения тот же, что у исходного Lumen: `com.ammar027.lumen`.

Длинные подписи прокручиваются после паузы только у выделенного элемента: в пункте
управления, настройках и названиях приложений. При уходе с элемента текст возвращается
в начало. Настройка «Уменьшить анимацию» отключает прокрутку.

## Установка

Скачайте `.ipk` из [релизов](https://github.com/oviron/lumen-webos/releases/latest)
и установите через [Dev Manager](https://github.com/webosbrew/dev-manager-desktop)
или webOS CLI:

```sh
ares-install --device lgtv com.ammar027.lumen_*_all.ipk
```

Репозиторий Homebrew Channel:

```
https://raw.githubusercontent.com/oviron/lumen-webos/hbc-repo/stable/apps.json
```

Не устанавливайте Developer Mode на телевизор с root: так можно потерять Homebrew Channel
и сам root.

Сама установка не меняет действие кнопки Home. Чтобы она открывала Lumen,
[назначьте его главным экраном](docs/native-home.md) или настройте
[перенаправление кнопки](docs/tv-experience.md).

## Обновление и удаление

Новую версию ставьте поверх старой: из Homebrew Channel или через `.ipk`, как при установке.
Обновление пакета сохраняет настройки и приложения.

Если вы назначили Lumen главным экраном, перед удалением верните LG Home
по [той же инструкции](docs/native-home.md). Если ставили перенаправление кнопки Home,
удалите `/var/lib/webosbrew/init.d/60-homehook` и остановите `watch.sh`. Затем удалите
приложение на телевизоре или командой:

```sh
ares-install --device lgtv --remove com.ammar027.lumen
```

## Сборка и перевод

Нужны Node 22.13+ с npm, Python 3.9+, git, rsync и curl. Скрипты исходного Lumen используют путь
`~/Developer/webos-launcher-tvos`: клонируйте туда или создайте симлинк на checkout.

```sh
git clone https://github.com/oviron/lumen-webos ~/Developer/webos-launcher-tvos
cd ~/Developer/webos-launcher-tvos
git clone https://github.com/partridgeworks/webos-launcher app
git -C app checkout 1e2c39b9a988ceb1b258e40e3592bda84a2aa076
npm ci --prefix app
npm ci --prefix tools
python3 tools/rebuild.py
python3 tools/build_release.py
```

`app/` не отслеживается: он собирается из закреплённого исходника и слоёв
[REBUILD.md](REBUILD.md). Перевод: [tools/ru.json](tools/ru.json).
[Последний слой](tools/apply_russian.py) подключает его ко всем экранам.
Проверка полноты и склонений выполняется при каждой сборке; отдельно:

```sh
node tools/check_russian.mjs
```

Готовый пакет и SHA-256 находятся в `release/`. В публичную сборку входят картины
из общественного достояния; шрифта Apple и логотипов сторонних приложений в ней нет.
Релизный workflow собирает пакет и публикует его в репозитории Homebrew Channel.

## Авторы и лицензия

Основа: [Lumen, ammar027](https://github.com/ammar027/lumen-webos) и
[webos-launcher, partridgeworks](https://github.com/partridgeworks/webos-launcher).
Использованы идеи и код [xcv58](https://github.com/xcv58) и
[Sam Renfrew](https://github.com/samrenfrew/lumen-webos).
[MIT](LICENSE), [уведомления о сторонних материалах](THIRD_PARTY_NOTICES.md).
Проект не связан с LG, Apple и разработчиками приложений.
