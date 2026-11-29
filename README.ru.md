![FOREST CLIMATE — демонстрация карточки](preview.webp)

# 🌿 FOREST CLIMATE

**Живой лесной климатический прибор для Home Assistant · by Antarikfox**

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5?logo=homeassistantcommunitystore&logoColor=white)](https://github.com/hacs/default/pull/15118) · [![Latest release](https://img.shields.io/github/v/release/Antarikfox/antarikfox-forest-climate-card)](https://github.com/Antarikfox/antarikfox-forest-climate-card/releases/latest)

[English documentation](README.md)

Карточка отображает температуру, влажность и опционально CO₂. Прозрачный корпус, динамические шкалы, пыльца, конденсат, индикатор комфорта и семь языков. Все растровые изображения WebP встроены в JS. Внешняя графика и интернет для отображения прибора не требуются. На изображении выше показаны тестовые значения.

## Установка через HACS

1. Открой **HACS** в Home Assistant и найди **FOREST CLIMATE** через поиск.
2. Выбери карточку, нажми «Скачать» и обнови страницу при необходимости.
3. Добавь **FOREST CLIMATE · by Antarikfox** на панель управления и выбери датчики температуры и влажности через визуальный редактор.

Карточка принята в основной каталог HACS. Добавлять пользовательский репозиторий не нужно. Если карточка пока не появилась в поиске, дождись обновления каталога HACS.

## Ручная установка

1. Скачай `antarikfox-forest-climate-card.js` и скопируй в `/config/www/forest-climate/`.
2. В настройках панели управления добавь ресурс `/local/forest-climate/antarikfox-forest-climate-card.js?v=280` типа «Модуль JavaScript».
3. Обнови страницу, добавь ручную карточку:

```yaml
type: custom:antarikfox-forest-climate-card
name: Спальня
temperature_entity: sensor.bedroom_temperature
humidity_entity: sensor.bedroom_humidity
language: ru
```

Замени примерные сущности на реальные. При наличии датчика CO₂ добавь `co2_entity`. Языки: `auto`, `ru`, `en`, `de`, `fr`, `es`, `ja`, `zh`. По умолчанию на панели виден только прибор. Для встроенного графика включи `inline_details: true`; история зависит от Recorder. Все основные параметры доступны через редактор.

## Настройки и обновление

Расширенный пример YAML приведён в [README.md](README.md). Конденсат является декоративной реакцией на порог влажности, а не измерением физического конденсата. Для обновления с 2.7 достаточно заменить JS и обновить кеш. Прежний штатный путь к PNG автоматически заменяется встроенной графикой; отдельный PNG больше не нужен. Не подключай одновременно старую и новую версии ресурса.

Проверка 2.8.0 проведена в Chromium на имитации HA. Установка в реальном HA и HACS для этой сборки ещё не подтверждена.