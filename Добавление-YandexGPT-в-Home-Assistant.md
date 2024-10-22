Чтобы настроить YandexGPT в Home Assistant, воспользуйтесь кнопкой ниже:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=yandexgpt_conversation)

Так же интеграцию можно настроить вручную. Для этого:
1. Откройте веб-интерфейс Home Assistant.
1. Перейдите в _Настройки_ → [_Устройства и службы_](https://my.home-assistant.io/redirect/integrations).
1. Нажмите на кнопку [_Добавить интеграцию_](https://my.home-assistant.io/redirect/config_flow_start?domain=openai_conversation) внизу.
1. В открывшемся списке выберите YandexGPT.
1. Укажите идентификатор каталога и ключ API:
   - Идентификатор каталога можно найти в [консоли управления Yandex Cloud](https://console.yandex.cloud/cloud) в самом верху. Так же его можно скопировать из URL в браузере: `https://console.yandex.cloud/folders/<идентификатор_каталога>`.
   - Чтобы получить ключ API, воспользуйтесь следующей инструкцией: [[Получение ключа API в Yandex Cloud]].