Чтобы добавить интеграцию в Home Assistant, воспользуйтесь кнопкой ниже:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=yandexgpt_conversation)

Так же интеграцию можно настроить вручную. Для этого:
1. Откройте веб-интерфейс Home Assistant.
1. Перейдите в _Настройки_ → [_Устройства и службы_](https://my.home-assistant.io/redirect/integrations).
1. Нажмите на кнопку [_Добавить интеграцию_](https://my.home-assistant.io/redirect/integration/?domain=yandexgpt_conversation) внизу.
1. В открывшемся списке выберите YandexGPT.
1. Укажите идентификатор каталога и ключ API.

## Получение идентификатора каталога

В самом начале необходимо [авторизоваться в Yandex Cloud](https://console.yandex.cloud/).

После авторизации вы попадете в [консоль управления Yandex Cloud](https://console.yandex.cloud/cloud). На открывшейся странице идентификатор каталога указан сверху, рядом с именем каталога. Так же его можно скопировать из URL в браузере: `https://console.yandex.cloud/folders/<идентификатор_каталога>` (нужен только сам идентификатор, а не ссылка целиком).

Подробнее про идентификатор каталога рассказано в [официальной документации](https://yandex.cloud/ru/docs/resource-manager/operations/folder/get-id).

## Получение ключа API

Для работы интеграции потребуется [создать сервисный аккаунт](https://yandex.cloud/ru/docs/iam/operations/sa/create) и [получить ключ API](https://yandex.cloud/ru/docs/iam/operations/api-key/create). Чтобы это сделать:
1. В консоли управления найдите сервис с названием _Identity and Access Management_.
1. Нажмите кнопку _Создать сервисный аккаунт_:
   - В открывшемся окне введите имя аккаунта (например, `hass`);
   - Выберите роли: `ai.languageModels.user` и `ai.imageGeneration.user`;
   - Нажмите _Создать_.

После создания нового аккаунта нажмите на него. На открывшейся странице:
1. Нажмите кнопку _Создать новый ключ_ на верхней панели.
1. Выберите _Создать API-ключ_.
1. В открывшемся окне:
   - Укажите описание ключа (например, «Для Home Assistant»)
   - В разделе _Область действия_ добавьте:
     - `yc.ai.foundationModels.execute`
     - `yc.ai.imageGeneration.execute`
1. Нажмите _Создать_.
1. Скопируйте ваш секретный ключ (после закрытия диалога значение ключа будет недоступно).
