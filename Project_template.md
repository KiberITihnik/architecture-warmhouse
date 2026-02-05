# Project_template

Это шаблон для решения проектной работы. Структура этого файла повторяет структуру заданий. Заполняйте его по мере работы над решением.

# Задание 1. Анализ и планирование

<aside>

Чтобы составить документ с описанием текущей архитектуры приложения, можно часть информации взять из описания компании и условия задания. Это нормально.

</aside

### 1. Описание функциональности монолитного приложения

**Управление отоплением:**

- Пользователи могут удалённо включать и выключать отопление в своих домах через веб-интерфейс.
- Система поддерживает только базовое управление — без настройки графиков, сценариев или интеграции с другими устройствами.
- Каждое подключение требует выезда специалиста для физической настройки системы.

**Мониторинг температуры:**

- Пользователи могут просматривать текущую температуру в доме через веб-интерфейс.
- Система поддерживает опрос датчиков температуры по запросу от сервера (pull-модель).
- Нет возможности хранить исторические данные или строить графики.

### 2. Анализ архитектуры монолитного приложения

- **Язык программирования:** Go  
- **СУБД:** PostgreSQL  
- **Архитектура:** Монолитная — все компоненты (веб-интерфейс, бизнес-логика, работа с БД) находятся в одном приложении.  
- **Взаимодействие:** Синхронное, последовательная обработка запросов.  
- **Подключение устройств:** Только через ручную настройку специалистом; пользователь не может самостоятельно добавить устройство.  
- **Масштабируемость:** Ограничена — невозможно масштабировать отдельные функции (например, только телеметрию).  
- **Развертывание:** Требует полной остановки и перезапуска всего приложения.  
- **Интернет-доступность:** Устройства доступны только через внутренний канал связи с сервером, без прямого доступа извне.

### 3. Определение доменов и границ контекстов

На основе анализа выделены следующие потенциальные домены для будущей микросервисной архитектуры:

- **Управление отоплением (Heating Management)** — отвечает за включение/выключение и настройку параметров отопления. 
- **Управление освещением (Lighting Control)** — отвечает за включение/выключение и настройку параметров  освещения.
- **Управление воротами/замками (Gate/Lock Control)** — отвечает за открытие/закрытие и настройку параметров ворот.
- **Видеонаблюдение (Surveillance)** - управление параметрами видеонаблюдения
- **Управление устройствами (Device Management)** — — регистрация, состояние, типы устройств.  
- **Пользовательский аккаунт (User Account / Identity)** — управление профилями и доступом. 
- **Телеметрия и логгирование (Telemetry)** — сбор, хранение и предоставление данных с датчиков.  
- **Интеграции с партнёрским оборудованием (Integration Hub)** — поддержка стандартных протоколов (MQTT, CoAP и др.). 

### 4. Проблемы монолитного решения

- **Низкая масштабируемость:** Невозможно масштабировать отдельные функции независимо.  
- **Сложность внедрения нового функционала:** Любое изменение требует полного тестирования и развертывания всего приложения.  
- **Отсутствие самообслуживания:** Пользователь не может самостоятельно подключать устройства.  
- **Ограниченная расширяемость:** поддерживает ограниченные типы устройств.  
- **Синхронная архитектура:** Не подходит для работы с большим количеством устройств и событий в реальном времени.  
- **Высокая зависимость от выездных специалистов:** Увеличивает стоимость подключения и снижает скорость роста клиентской базы.

### 5. Визуализация контекста системы — диаграмма C4

[Диаграмма контекста C4: монолитное приложение "Тёплый дом на сайте www.plantuml.com"](https://www.plantuml.com/plantuml/png/bPDBRn9H5CVtV8ehcs9Ic8qhLurWDAOcA7LD1hW2oJp8p2NM7IrMJJ0s6XSkJ9jeZ5kaZ58UmrSuznlvFxSZj3WiN37tFCx_TnxiXSeELDTrChVQNjtfDgHeATK9xrfMOByeDDkgrQrrGndKVKz9JnNglcjr7DlZd7oe6awxPXNlvCjiUlPuttBjKCa0fcgHCmvLeSFLCwgj72agB-5rHU8IfRRT36nNFFS3aQMl-WCjQQO7T2beJ37DivbCMGQXx-KOOHSnvnGZuXtznk-8XlgO8dvdsVUHPZH48YmKwTT2zsbE2mHUK9mKf67sTkOA8kVwdk-WlwhTwN3w5uev6iaJbEMlID1IzsW2Kqo_A89n0kDE2kcE8VXcueSWcwsYAKQr6E4h4yrt1L1YVh6F9V1z8V204w4HJEXDztLF3rR4fLgkKODCsGzLCv2L9_j6zBkHNAm5n-Qvq0Dz0dNqa3gpKtsoAw1m19qUF9VynNxEcgIoK0IM1APw_r3bGkc5ljdB9nFp1W3JRMrms1byoOWO0H77rtZDjBOgNnTkIHjNzdThOztd1j7DvlprQUhy3SjvClS9dyKLoPHNoJGeEH3u6GhKcgBuU_IMf5iqqeDD8m_cgNIIEzqyhS_wQBq5K1gn4N9_vXc1EyQ8Ni60BV10C9lKRXZyuS51kG8zbhifPAw3VfYhCXrPjCJZxJzZvZAFIlUAgLNMIpqp036Gjg-KQQm7VcgbP4l_ySUuMN5FUeskw_m1)

[Диаграмма контекста C4: монолитное приложение "Тёплый дом в проекте"](/plantUML_diagrams/task1/task1_C4.pluml)

> Диаграмма создана с использованием PlantUML и отображает взаимодействие монолитного приложения с пользователями, датчиками температуры и модулями отопления.

# Задание 2. Проектирование микросервисной архитектуры

## **1. Декомпозиция приложения на микросервисы (To-Be архитектура)**

На основе выделенных ранее DDD-контекстов и требований к новой системе, предлагаю следующую структуру микросервисов:

| Название микросервиса | Ответственность | Технологии (пример) |
|------------------------|------------------|----------------------|
| **Identity Service** | Аутентификация, авторизация, управление пользователями | JWT, OAuth2, PostgreSQL |
| **Device Management Service** | Регистрация, управление, статус устройств | PostgreSQL, gRPC/REST |
| **Heating Control Service** | Управление отоплением | PostgreSQL, MQTT, Redis |
| **Lighting Control Service** | Управление освещением | PostgreSQL, MQTT |
| **Gate Control Service** | Управление воротами/замками | PostgreSQL, MQTT |
| **Telemetry Service** | Сбор и хранение метрик с датчиков | TimescaleDB, Kafka |
| **Notification Service** | Отправка уведомлений (email, push, SMS) | SMTP, Firebase, RabbitMQ |
| **Integration Hub** | Интеграция с партнёрскими устройствами | REST API, адаптеры |
| **UI Gateway / API Gateway** | Единая точка входа для фронтенда | Kong, Traefik, OAuth |
| **Dashboard Service** | Визуализация данных, сценарии, телеметрия | React/Vue, WebSocket |
| **Rules Engine** | Управление сценариями (триггеры → действия) | DSL, In-Memory DB, Kafka |

> **As-Is (монолит):** Go + PostgreSQL, всё в одном приложении.  
> **To-Be (микросервисы):** Набор автономных сервисов, связанных через REST, gRPC и асинхронные очереди (Kafka, RabbitMQ).

---

## **2. Взаимодействие между микросервисами и базами данных**

- **Синхронное:** gRPC/REST (например, `UI Gateway` -> `Identity Service`).
- **Асинхронное:** Через брокеры сообщений (например, `Telemetry Service` -> `Rules Engine` через Kafka).
- **Базы данных:** Каждый сервис использует свою БД (PostgreSQL, Redis, TimescaleDB), без общего доступа к БД другого сервиса (Database per Service Pattern).

---

**Диаграмма контейнеров (Containers)**

[Диаграмма контекста C4 контейнеров на сайте www.plantuml.com"](https://www.plantuml.com/plantuml/png/bLNDRjj64BxhARO-sK1iNNhgAVunOYDneLXCUnHMr9fQX5mQosNTe2XWXsbSm4NS12sQKuEsBo0x5geeDlKAis-KcQKeqP9yy8dS9UURRxxvPlTXOhWsQHJMlfBA3zEEO5rZ3fDlwdNDZzO2QRffEqs4zcDbX39hVXpL3qEkA6OrCPrGjkkRNwysQElPtfDwn1CZD6wrDZ62IoNqsY7XrumqeM2JNRObUQ1vn0vYpPRWN_iMHl3Pdi4d1bUGm_KIMsLUlBeXsBhskz88twHQr6eDePDOBHEf1nZu0N8C-mt-n-SbzEnBwDDwYRwzWy_GGpJSWRvzpMm6rt23Ftw4V9m5UaihjUOB91srDk9KTRX-iTmUlpnOJ6o5_LHZqqgM0sx44QU_rnkxx56n8WAUvk90FcTrzZXMWQFq9s8Ca4FFdZFacjjJ64AFmQNz1R6l79qgzf5ejrA9aT-BDdksInZxWli6CRzBXODy3pTKjJsshx3IJ_Q4mMYXAESpsB8Z57Q5YE-ENrbJw1-axu0VnPYa4IScqABvz8dBzH-Cx35gUacAOXa3w3DS3ga8cpaYFHHrC9Ef8mYq5GMHGPGjjs9xNF50H9ZuFjbiPa_iIzpEgLJCTxamOrTm8rM0A3l5c_kcut2IQrzqP79tKJbr1qRJBRYUIM54YEoDiubNliy9wCb893uFnTQ6I_OFN23sCKFEVLV708Opm2esya3wI3jM6F9jPJa7tzpp6aKHIBzV6BJaFDTmdOOY8GVHassh07SdI8_vmNDUKBIl7K2FsCqfAvKHWNPiMdWua7ccEsmdRKyLtcvw3l03GQ6UD_OjFazWM4WyA8mB7qbzp5da-hbMpkFsZsOv4Ig9tQ3_GJwsfwGNSs7NC2BNk-qCSSyerzvJpyFKEnxAib858aC8xPIQCr0-rsvxNeBTHZdasg08hSBGYslB5xiq9qIIXDLHpNMYLziNuVWWcymvl4UGoVpQZ5n2aLHH4sCefFnvUl30Nz0hN6n_XG7DnAAuoV-LoOVVRURaf5uCx2lIbxfHQX3iDpPdmolZVDynlGkodDTxZECCr2rIyoPr5yKL357ND_Pq2Zogze-Eox9D1MnrofqNAvTEXZXEvrl338EATGXXKbh5WlCbtWwQEGFAo-vl93g9jESkjyqMJJx1DTAaYsRRZhWC2zZo1AWKHUDEW1TkZivAwxWxXDaJHBsmPyuQRmYpE2MgODNMlKC0vrsu6RE3ON7B8gihcrLQLdieL2UDmYy0)

[Диаграмма контекста C4 контейнеров в проекте"](/plantUML_diagrams/task2/ContainersDiagram.pluml)

**Диаграмма компонентов (Components)**

[Диаграмма контекста C4 контейнеров на сайте www.plantuml.com"](https://www.plantuml.com/plantuml/png/VPBFRjD04CRlUOeXfo8rzOKJfqAA2b8YfMbwZhREobd9zfhTDQWtqgfmA58b7g0N3bpTaWZJaEGLPj-86STA2N-usEjPps--xzjjx5idZCkJkF58fM6SZoICdSliqo0mukrUfDmuFysjDA5EdKpTNgYJ88j5oZqjwqQnEWtQJrezBfrqEq4Yh9E6IiEsJZATSa_6_8PJBfQmgSA14f4H2RJWGBvHeOIkI4Ka4zuxbePBZKQRnWgLIhCpgduQ9b7YTg7vpvOcRHvgVk9dNFbtME0Tpd662onn1lx2J_mvbPVudLUqMU0FB9kFULOjRKTaYW3FUg-W8ywaMJFXHJZM4C2XIYly9tz9b2c12tyDX5hw3tYF1RmS37h4Uy3PjJHgUfvRCcCjT7Iamb-qtk1jfVMMAESLXHvBKbOGVxeBbSuvMPZIjFTO-kkj2KPccZ1zUbdbj3bZQ4zR5nbvVDJXhtR_v008kS8PJs88bbkGvBLpmp1MjAR_kqU30RIhhmecndfj6x-Hb9AaiVdP9iOgtSb_0-xBU1tjGo2KuXK1btW7vBsavOBqJLeufzfNAjnZoMFhJ9cmQQvDunUQKfzlK8bROKcZFmA7HVM5l_AN3A4aVcTiUyORGjMNvez3-8irVz6ias9x-p8TyKt_2G00)

[Диаграмма контекста C4 контейнеров в проекте"](/plantUML_diagrams/task2/ComponentsDiagram.pluml)

**Диаграмма кода (Code)**

[Диаграмма контекста C4 контейнеров на сайте www.plantuml.com "](https://www.plantuml.com/plantuml/png/XP1BQiCm48RtFiKi4rfV80IJKB9hARGdKAHfK94b8ykc9HJwsFOmNVHXw2DNa6zKQKoYP9M5nzAlR_vVcbdjc7LDgJAkM5t3LQDmeLTI8wmpW1pEPUscKIt0Xbe7yGIO454QnKBoc6IBfMcHJgwTbNe5KWmds3BLC8UZHOlQ0SOwpXvIw3PkrqUxCwE5TD9euDiLwNDE8gFV4727l0d-oPII3btTVOMqls3LTD1EuN9vYzmL89XZk-OKl2RxfJ4AcJxoZZdVQscD552XlJ6sf6jbUxFDys9uzGJw9__dt_r7_-W_VTS_4qP0kiG4V1UuJI2_-rV_rRy4Ff4n-0YMSeV1H7OJ8Zl_6xuV_qRa3BLeIlKF)

[Диаграмма контекста C4 контейнеров в проекте"](/plantUML_diagrams/task2/CodeDiagram.pluml)

# Задание 3. Разработка ER-диаграммы


## **1. Идентификация сущностей**

С учетом целей бизнеса и функциональности To-Be экосистемы, выделим ключевые сущности:

- **User** — пользователь системы.
- **House** — дом/помещение, к которому подключены устройства.
- **Device** — умное устройство (например, датчик, реле, ворота).
- **DeviceType** — тип устройства (отопление, освещение, ворота и т.д.).
- **TelemetryData** — телеметрия, собираемая с устройств (температура, статус и т.д.).
- **Scenario** — пользовательские сценарии (например, "вечеринка", "ночь").
- **Action** — действия, выполняемые в рамках сценариев.
- **PartnerDevice** — устройства партнёров (внешние интеграции).

---

## **2. Определение атрибутов**

| Сущность        | Атрибуты |
|------------------|----------|
| **User**         | id, email, name, phone, created_at, updated_at |
| **House**        | id, address, user_id (FK), created_at, updated_at |
| **Device**       | id, serial_number, type_id (FK), house_id (FK), status, last_seen, created_at, updated_at |
| **DeviceType**   | id, name, description, protocol |
| **TelemetryData**| id, device_id (FK), metric_type, value, timestamp |
| **Scenario**     | id, name, description, user_id (FK), created_at |
| **Action**       | id, scenario_id (FK), device_id (FK), command, params |

---

## **3. Описание связей**

- **User — House**: 1 ко многим (один пользователь может владеть несколькими домами).
- **House — Device**: 1 ко многим (один дом может содержать много устройств).
- **Device — DeviceType**: Многие к одному (устройства имеют один тип).
- **Device — TelemetryData**: 1 ко многим (одно устройство может генерировать много телеметрии).
- **User — Scenario**: 1 ко многим (один пользователь может создавать много сценариев).
- **Scenario — Action**: 1 ко многим (один сценарий может содержать много действий).
- **Action — Device**: Многие к одному (одно действие влияет на одно устройство).

---

## **4. ER-диаграмма (на языке PlantUML)**

[ER-диаграмма в проекте"](plantUML_diagrams/task3/ER_diadrams.pluml)

---

## **Вывод**

- Определены ключевые сущности: `User`, `House`, `Device`, `DeviceType`, `TelemetryData`, `Scenario`, `Action`.
- Установлены связи между ними: 1 ко многим, многие к одному.
- Создана **ER-диаграмма**, отражающая логическую структуру данных будущей системы.
- Данная модель может быть использована для проектирования баз данных в каждом микросервисе, где требуются данные о пользователях, устройствах и телеметрии.

# Задание 4. Работа с docker и docker-compose

Для проверки docker и docker-compose.

1) открой декстопный докер
2) в проекте перейди в cd apps
3) выполни docker compose up -d --build  
4) Для проверки можно использовать Postman коллекцию smarthome-api.postman_collection.json и вызвать:

- Create Sensor
- Get All Sensors

Должно при каждом вызове отображаться разное значение температуры

Ревьюер будет проверять точно так же.

--------
Пятое задание — дополнительное. Его можно сделать по желанию. Чтобы ревьюер быстрее проверил ваше решение, укажите, сделали вы это задание или нет. Для этого оставьте нужный эмодзи около заголовка задания:

✅ — вы выполнили задание.

# ✅ Задание 5. Создание и документирование API

### **1. Выбранные типы API**

- **REST API** — для синхронного взаимодействия: управление устройствами, получение телеметрии, отправка команд.
- **AsyncAPI** — для асинхронных событий: уведомления, срабатывание правил, телеметрия от датчиков.

---

### **2. REST API (OpenAPI 3.0)**

#### **a. Device Management Service**

```yaml
openapi: 3.0.0
info:
  title: Device Management API
  version: 1.0.0
  description: API для управления устройствами
paths:
  /devices/{deviceId}:
    get:
      summary: Получить информацию об устройстве
      parameters:
        - name: deviceId
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Информация об устройстве
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Device'
        '404':
          description: Устройство не найдено
        '500':
          description: Внутренняя ошибка сервера
  /devices/{deviceId}/command:
    post:
      summary: Отправить команду устройству
      parameters:
        - name: deviceId
          in: path
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Command'
      responses:
        '202':
          description: Команда принята
        '400':
          description: Некорректный запрос
        '500':
          description: Внутренняя ошибка сервера
components:
  schemas:
    Device:
      type: object
      properties:
        id:
          type: integer
        serial_number:
          type: string
        type_id:
          type: integer
        house_id:
          type: integer
        status:
          type: string
    Command:
      type: object
      properties:
        action:
          type: string
        params:
          type: object
```

---

#### **b. Telemetry Service**

```openapi: 3.0.0
info:
  title: Telemetry API
  version: 1.0.0
  description: API для получения телеметрии
paths:
  /telemetry/device/{deviceId}:
    get:
      summary: Получить последние данные телеметрии по устройству
      parameters:
        - name: deviceId
          in: path
          required: true
          schema:
            type: integer
        - name: limit
          in: query
          schema:
            type: integer
            default: 10
      responses:
        '200':
          description: Данные телеметрии
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Telemetry'
        '404':
          description: Данные не найдены
        '500':
          description: Внутренняя ошибка сервера
components:
  schemas:
    Telemetry:
      type: object
      properties:
        id:
          type: integer
        device_id:
          type: integer
        metric_type:
          type: string
        value:
          type: number
        timestamp:
          type: string
          format: date-time
```

---

#### **c. Heating Control Service**

```yaml
openapi: 3.0.0
info:
  title: Heating Control API
  version: 1.0.0
  description: API для управления отоплением
paths:
  /heating/{deviceId}/control:
    post:
      summary: Управление отоплением
      parameters:
        - name: deviceId
          in: path
          required: true
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/HeatingRequest'
      responses:
        '200':
          description: Команда выполнена
        '400':
          description: Неверные параметры
        '500':
          description: Внутренняя ошибка сервера
components:
  schemas:
    HeatingRequest:
      type: object
      properties:
        action:
          type: string
          enum: [on, off]
        temperature:
          type: number
```

---

#### **d. Rules Engine API**

```openapi: 3.0.0
info:
  title: Rules Engine API
  version: 1.0.0
  description: API для управления правилами
paths:
  /rules:
    post:
      summary: Создать новое правило
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Rule'
      responses:
        '201':
          description: Правило создано
        '400':
          description: Некорректный запрос
        '500':
          description: Внутренняя ошибка сервера
    get:
      summary: Получить список правил
      responses:
        '200':
          description: Список правил
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Rule'
        '500':
          description: Внутренняя ошибка сервера
components:
  schemas:
    Rule:
      type: object
      properties:
        id:
          type: integer
        trigger:
          type: object
        action:
          type: object
```

---

## **3. AsyncAPI (для уведомлений и телеметрии)**

```yaml
asyncapi: 2.6.0
info:
  title: Smart Home Events API
  version: 1.0.0
  description: Асинхронные события в экосистеме
channels:
  /telemetry/events:
    subscribe:
      summary: Новые данные телеметрии
      message:
        payload:
          type: object
          properties:
            device_id:
              type: integer
            metric_type:
              type: string
            value:
              type: number
            timestamp:
              type: string
              format: date-time
  /notifications/alerts:
    publish:
      summary: Уведомления
      message:
        payload:
          type: object
          properties:
            userId:
              type: integer
            message:
              type: string
            priority:
              type: string
```
