# CONVAY — Кредитный Конвейер Нового Поколения

> Собственная разработка. Bank-grade, ГОСТ-совместимый кредитный конвейер на Rust + TypeScript.
> Без legacy-зависимостей. Без Java. Без компромиссов.

---

## Философия

- **Rust everywhere** — backend, BPM engine, crypto, desktop app
- **Zero Java** — никакого Camunda, Drools, FOP, JasperReports
- **ГОСТ-first security** — ГОСТ 34.12/34.13 (Кузнечик/Магма), ГОСТ Р 34.10-2012 (ЭЦП), ГОСТ Р 57580.1
- **Своё > чужое** — BPM engine, rules engine, document generator — всё custom
- **Скорость** — latency < 50ms на scoring decision, throughput 10K+ заявок/мин

---

## Почему своё: как топ-банки мира пришли к тому же решению

### Тезис

> Каждый банк, ставший технологическим лидером, в итоге **выбросил вендорские решения и написал своё**.
> Это не NIH-синдром. Это закономерность. Кредитный конвейер — ядро бизнеса банка.
> Отдавать ядро на аутсорс вендору — как нанимать чужого пилота для формулы-1.

### Россия: кто пишет своё и почему

#### Сбер

- Крупнейший банк РФ. Полностью собственная разработка кредитного конвейера.
- Обрабатывает **миллионы заявок в день**. Решение по pre-approved клиентам — **менее 2 минут**.
- Собственная ML-платформа после потери доступа к западным облакам (2022). Внутренний PaaS — **Platform V**.
- ML-скоринг снизил дефолтность на **15-20%** по сравнению с классическими скоркартами.
- **Вывод:** При масштабе Сбера ни один вендор не выдержал бы нагрузку и скорость изменений.

#### Тинькофф (T-Bank)

- Самый технологичный банк РФ. **Ни одного отделения** на старте. Весь кредитный конвейер — in-house с первого дня.
- Решение по кредиту: **~30 секунд** для существующих клиентов, **2-7 минут** для новых.
- Модели скоринга (XGBoost/LightGBM) **переобучаются еженедельно** — ни один вендор не обеспечит такой цикл.
- Активно используют **альтернативные данные**: поведение в приложении, паттерны транзакций, device fingerprinting.
- Decision engine позволяет бизнес-аналитикам менять правила **без деплоя кода**.
- **Вывод:** Скорость итераций — главное конкурентное преимущество. Вендор = бутылочное горлышко.

#### Альфа-Банк

- Начинали с вендорских решений (ЦФТ, Camunda). Перешли на **in-house разработку** в 2018-2019.
- Команда выросла до **3000+ разработчиков**. Domain-driven design, микросервисы.
- Camunda тяжело кастомизировали, потом начали **заменять на собственную оркестрацию**.
- **Вывод:** Даже стартуя с вендора, крупный банк неизбежно перерастает его и переписывает.

#### ВТБ

- Исторически зависел от вендоров. Создал **"ВТБ Диджитал"** — отдельное IT-подразделение.
- К 2023 году **~60% розничных кредитов** выдаётся через полностью автоматические цифровые каналы.
- **Вывод:** Даже консервативные банки вынуждены строить своё для выживания.

### Мир: тот же паттерн

#### Capital One (США)

- **Пионер data-driven кредитования**. Основан data scientists в 1994.
- Полностью собственный decisioning engine. **11 000+ инженеров**.
- Первый крупный банк, **закрывший все физические дата-центры** (2020) — all-in на AWS.
- Тысячи ML-экспериментов **одновременно** — A/B тестирование кредитных политик в реальном времени.
- **Вывод:** Владение технологией = структурное преимущество по стоимости привлечения клиента.

#### Goldman Sachs (Marcus)

- Платформа потребкредитования **с нуля** (2016). Собственный credit decisioning engine.
- Выдали **$10B+** потребительских кредитов к 2022.
- Greenfield approach: никаких legacy-систем, чистая архитектура.
- **Вывод:** Даже инвестбанк, входя в розницу, строит своё — vendor lock-in неприемлем.

#### JPMorgan Chase

- Бюджет на технологии: **$15B+ в год** (2023-2024), ~половина на новую разработку.
- Платформа **COIN** для коммерческого кредитования автоматизировала то, что раньше требовало **360 000 человеко-часов** в год.
- Собственные ML-модели на transformer и graph neural networks.
- **Вывод:** При таком бюджете вендорское решение — капля в море. Своё масштабируется лучше.

#### Необанки (Revolut, Monzo)

- **Revolut**: in-house lending platform, ML-скоринг, решение в **реальном времени** для существующих клиентов по транзакционной истории.
- **Monzo**: внутренний скоринг оказался **более предсказательным**, чем данные бюро, для их сегмента.
- **Вывод:** Даже стартапы на ранней стадии строят своё — потому что в этом суть продукта.

### Почему вендоры проигрывают

| Проблема вендора | Наше решение |
|-----------------|-------------|
| **Интеграция модели — 6-12 месяцев** (ЦФТ, Neoflex) | Hot-swap моделей за секунды через Python scoring service |
| **Monolith / медленные релизы** (ЦФТ: Oracle + PL/SQL) | Rust микросервисы, independent deployment |
| **BPMN/XML bloat** (Camunda) | Свой DSL: pipeline-as-code на YAML, читаемо и версионируемо |
| **Производительность** (Java GC pauses при нагрузке) | Rust: zero-cost abstractions, предсказуемая latency |
| **Vendor lock-in** (Oracle лицензии, проприетарные форматы) | Полный open-source стек + GOSTDB |
| **Санкции** (отзыв лицензий, прекращение поддержки) | Весь стек — импортонезависимый |
| **Черный ящик** (вендорские модели скоринга) | Полная explainability: SHAP values, decision trace |
| **Стоимость при масштабе** ($50-100M+/год лицензий) | Фиксированная стоимость разработки, нулевые лицензии |

### Итог

```
    Вендорское решение          Своя разработка (CONVAY)
    ──────────────────          ────────────────────────
    Быстрый старт               Инвестиция на старте
    ↓                            ↓
    Кастомизация → боль          Полный контроль с day 1
    ↓                            ↓
    Перерастаешь вендора          Растёшь вместе с системой
    ↓                            ↓
    Переписываешь всё равно      Уже написано правильно
    ↓                            ↓
    Потерянные 3-5 лет           Конкурентное преимущество
```

> **Мы не изобретаем велосипед. Мы строим болид — как это делают все, кто побеждает.**

---

## Обзор рынка кредитных конвейеров

### Текущие игроки (РФ)

| Вендор | Стек | Клиенты | Слабости |
|--------|------|---------|----------|
| **ЦФТ** | Java + Oracle + PL/SQL | 400+ банков (средние/малые) | Monolith, медленные обновления, Oracle lock-in |
| **Neoflex** | Java + Camunda | Крупные банки (до перехода на своё) | Долгая кастомизация, ограниченный ML |
| **Диасофт (Digital Q)** | Java + SOA → микросервисы | Универсальные, розничные, инвестбанки | Тяжеловесный, 30 лет legacy интеграций |
| **R-Style (RS-Bank)** | Классический стек | Средние банки | Legacy, слабая цифровизация |

---

### Глубокий разбор: вендоры кредитных конвейеров в РФ

#### 1. Диасофт (Digital Q)

| | |
|---|---|
| **Основан** | 1991, IPO на MOEX 2023, ПАО «Диасофт», 34 года на рынке |
| **Платформа** | FLEXTERA (legacy SOA) → **Digital Q** (микросервисы) |
| **Клиенты** | 150+ организаций, 250+ проектов ежегодно |
| **Стек** | Java/Spring, Apache Camel, Oracle → PostgreSQL, своя Digital Q.DataBase |
| **Кредитование** | Digital Q.Consumer (розница) + Digital Q.Corporate (корп.) |
| **Модули** | CoreBanking, Risk&Compliance, Reporting, Integration, BI |
| **Сильные стороны** | Полная экосистема (100+ продуктов), отчётность ЦБ из коробки, compliance, collection, своя СУБД |
| **Слабости** | 30+ лет legacy, тесная связь компонентов, нет desktop/offline, rule-based скоринг, vendor lock-in (свой UI framework + СУБД), дорогая кастомизация |

#### 2. ЦФТ (Центр Финансовых Технологий)

| | |
|---|---|
| **Основан** | 1991, Новосибирск |
| **Платформа** | **ЦФТ-Банк** (core banking), 360+ готовых продуктов, 2400+ функц. приложений |
| **Клиенты** | 400+ банков (крупнейший по кол-ву клиентов в РФ) |
| **Стек** | Java + Oracle + PL/SQL, переход на PostgreSQL |
| **Кредитование** | Кредитный модуль в составе ЦФТ-Банк, отдельный кредитный конвейер |
| **Последнее** | Расширение передачи данных в БКИ, контроль операций с цифровым рублём (115-ФЗ), защита SWIFT MX |
| **Сильные стороны** | Максимальный охват рынка, зрелая отчётность ЦБ, хорошая поддержка БКИ-выгрузок |
| **Слабости** | Монолитная архитектура, Oracle lock-in (медленный переход на PG), PL/SQL legacy, медленные обновления, 6-12 мес на интеграцию новой ML-модели |

#### 3. GreenData

| | |
|---|---|
| **Основан** | Low-code платформа корпоративного уровня |
| **Платформа** | **GreenData Low-Code** (10 модулей: данные, BPMN 2.0, UI, интеграции, AI/ML, отчётность) |
| **Клиенты** | Московская биржа, ВЭБ.РФ, ПСБ, ВкусВилл |
| **Стек** | Low-code, визуальный BPMN 2.0, ETL, Kafka |
| **Кредитование** | Кредитный конвейер, управление залогами и лимитами, электронный кредитный комитет, collection |
| **Скорость внедрения** | Прототип за 5 дней, MVP за 1 месяц, пром за 3 месяца |
| **Сертификация** | ФСТЭК, 152-ФЗ, PCI DSS |
| **Сильные стороны** | Быстрая разработка (low-code), BPMN 2.0, 10K+ одновременных пользователей, кредитный комитет из коробки, управление залогами |
| **Слабости** | Low-code = ограничения при сложной кастомизации, зависимость от платформы, непрозрачный ML (встроенный AI/ML модуль), не банко-специфичная платформа (универсальная) |

#### 4. Neoflex

| | |
|---|---|
| **Основан** | 2005 |
| **Платформа** | Neoflex Origination (кредитный конвейер на BPM) |
| **Клиенты** | Крупные банки (многие позже перешли на in-house) |
| **Стек** | Java, Camunda BPM, микросервисы |
| **Кредитование** | Configurable BPM pipeline, retail + SME lending |
| **Сильные стороны** | Конфигурируемый BPM, опыт в крупных банках, low-code для бизнес-правил |
| **Слабости** | По сути Camunda-обёртка, долгая кастомизация, ограниченный ML, крупные клиенты уходят на in-house |

#### 5. Форсайт (Fsight) — «Кредитный конвейер»

| | |
|---|---|
| **Платформа** | «Форсайт. Кредитный конвейер» |
| **Модули** | Регистрация заявок, оценка кредитоспособности, мониторинг мошенничества, комплаенс-контроль, документация, контроль платежей, работа с должниками, аналитика |
| **Стек** | In-Memory вычисления, Big Data / Data Mining, открытый API |
| **Совместимость** | Российские СУБД и ОС, интеграция с ЭЦП и биометрией |
| **Сильные стороны** | Полный цикл от заявки до взыскания, In-Memory для больших объёмов, Data Mining для обогащения, гибкая настройка без программистов |
| **Слабости** | Менее известен на рынке, меньше публичных внедрений, закрытая документация |

#### 6. Баланс-Платформа (Balance Platform)

| | |
|---|---|
| **Основан** | 2017, 400+ человек, выручка 2 млрд руб./год |
| **Платформа** | Специализированный вендор кредитных конвейеров (не core-banking) |
| **Продукты** | Кредитный конвейер, Decision Engine, система проверки (OCR, обогащение), Collection |
| **Масштаб** | Через платформу выдано **2 трлн руб.** на жильё и авто. 25+ продуктов в реестре РПО |
| **Отрасли** | Банки, МФО, автодилеры, каршеринг, ритейл, застройщики, госсектор |
| **Безопасность** | ЦОДы Tier III, ФЗ-152, ISO 27001, ГОСТ-шифрование (ФСБ/ФСТЭК), AES-256 |
| **Награды** | Finnext 2025 (импортозамещение), CNews Forum 2025 («Система принятия решений года»), Премия Рунета |
| **Сильные стороны** | Единственный с кредитным конвейером как **отдельным продуктом** (не модуль АБС). Decision Engine как ключевая фича. Мультиотраслевой |
| **Слабости** | Не core-banking (нужна интеграция с АБС), закрытый стек |

#### 7. R-Style Softlab (RS-Bank)

| | |
|---|---|
| **Основан** | 1994, 600+ сотрудников, группа Россельхозбанка |
| **Платформа** | **RS-Bank** — core-banking система, 100+ IT-решений |
| **Продукты** | RS-Bank, RS-InterBank (ДБО), RS-Connect (госорганы), RS-DataHouse (аналитика), RS-Digital Ruble |
| **Охват** | Каждая 4-я финансовая организация РФ использует продукты R-Style |
| **Особенности** | Все продукты в реестре РПО, решение «Банк под ключ», исламское финансирование (RS-Islamic Banking) |
| **Сильные стороны** | Зрелый core-banking, широкий охват, ДБО из коробки, аналитическое хранилище |
| **Слабости** | Legacy-архитектура, кредитование как модуль RS-Bank (не отдельный продукт) |

#### 8. Газпромбанк.Тех (ГПБ Tech) — In-house

| | |
|---|---|
| **Тип** | Инхаус IT-подразделение Газпромбанка (Генлицензия ЦБ №354) |
| **Команды** | IT розничного кредитования, IT корпоративного кредитования, фронтальные системы, омниканальная платформа, Data Science |
| **Конвейер** | Собственный, связывает несколько десятков систем банка в единый механизм выдачи |
| **Особенности** | Переход на Open Source, Agile, собственная DS экспертиза, финтех-акселератор |
| **Сильные стороны** | Полный контроль, кросс-функциональные команды, ML-скоринг in-house |
| **Слабости** | Только для ГПБ, не тиражируемое решение |

#### 9. IT_ONE — Заказная разработка

| | |
|---|---|
| **Основан** | 2020, 2500+ специалистов (60% Senior), 250+ проектов одновременно |
| **Кейс** | Создание с нуля розничного кредитного конвейера для топ-банка РФ (кредитные карты ФЛ) |
| **Стек кейса** | Apache Kafka, OpenShift, React, TypeScript |
| **Другие кейсы** | Цифровой рубль, система клиентских данных, корпоративная шина, MDM |
| **Сильные стороны** | Микросервисная архитектура, опыт в крупных банках, быстрый найм (150+/мес) |
| **Слабости** | Заказная разработка (не продукт), зависимость от подрядчика, Java-стек |

#### 10. АПИКС (ДОМ.РФ) — In-house пример

> Источник: habr.com/ru/companies/domrf/articles/673628/

| | |
|---|---|
| **Система** | АПИКС — ипотечный кредитный конвейер Банка ДОМ.РФ |
| **Стек** | Java + React + Camunda BPM + MQ + REST |
| **Архитектура** | 60+ микросервисов, оркестрация Camunda BPMN |
| **Каналы** | UI оператора, ЛК ипотеки (клиент), внешний API (партнёры), лендинг для застройщиков |
| **Интеграции** | СПР, СПАРК, ДаДата, ЕСИА, Росреестр, АБС, КриптоПро MyDSS, DocStore |
| **Команда** | 90+ человек (TL, PO, BA, SA, BE, FE, QA, DevOps) |
| **Процесс** | Kanban (анализ) + Scrum (разработка), TeamCity CI, Prometheus+Grafana, ELK |
| **Уроки** | Camunda как оркестратор, domain-driven декомпозиция, отдельные команды на техдолг |

### Сравнительная таблица всех вендоров

| Параметр | Диасофт | ЦФТ | GreenData | Баланс-Платформа | Neoflex | R-Style | Форсайт | CONVAY |
|----------|---------|-----|-----------|-----------------|---------|---------|---------|--------|
| **Тип** | Платформа | Core-banking | Low-code | Спец. вендор | Заказная разр. | Core-banking | Платформа | **Свой продукт** |
| **Язык** | Java | Java+PL/SQL | Low-code | Неизвестен | Java | Неизвестен | Неизвестен | **Rust + Python** |
| **BPM** | Свой SOA | Встроенный | BPMN 2.0 | Свой | Camunda | Встроенный | Свой | **YAML DSL** |
| **ML scoring** | Rule-based | Rule-based | AI/ML модуль | Decision Engine | External | Rule-based | Data Mining | **Python FastAPI** |
| **Model hot-swap** | Нет | Нет | Неизвестно | Неизвестно | Нет | Нет | Неизвестно | **Да** |
| **Desktop offline** | Нет | Нет | Mobile app | Нет | Нет | Нет | Нет | **Dioxus native** |
| **Своя СУБД** | Да (Q.DB) | Нет | Нет | Нет | Нет | Нет | Нет | **Да (GOSTDB)** |
| **Collection** | Да | Да | Да | Да | Нет | Да | Да | Phase 7 |
| **Залоги/лимиты** | Да | Да | Да | Нет | Нет | Да | Нет | Phase 7 |
| **Кред. комитет** | Да | Да | Да | Нет | Нет | Нет | Нет | `convay-bpm` |
| **Vendor lock-in** | Высокий | Высокий | Средний | Средний | Низкий | Высокий | Средний | **Нулевой** |
| **В реестре РПО** | Да | Да | Да | Да (25+ продуктов) | Да | Да | Неизвестно | Планируется |

### Общие слабости ВСЕХ вендорских решений

1. **Java-монокультура** — все вендоры (кроме GreenData) на Java/Spring. GC pauses, высокое потребление RAM
2. **Rule-based скоринг** — ML-модели либо отсутствуют, либо вызываются как внешний сервис с latency
3. **Нет desktop/offline** — все работают только через браузер. Отделения зависят от сети
4. **Vendor lock-in** — собственные UI frameworks, проприетарные форматы, привязка к СУБД вендора
5. **Медленный цикл обновления** — интеграция новой модели/правила = месяцы через вендора
6. **Стоимость** — лицензии + внедрение + кастомизация + поддержка = десятки млн ₽/год
7. **Нет champion/challenger** — невозможно A/B тестировать модели скоринга в production
8. **Explainability** — нет SHAP/LIME, что становится требованием регулятора

### Что вендоры делают ХОРОШО (и что берём в CONVAY)

| Сильная сторона рынка | Кто | Как применяем |
|----------------------|-----|---------------|
| Полная экосистема (АБС + кредиты + отчётность) | Диасофт, ЦФТ, R-Style | Модульность: начать с конвейера, расширять |
| Отчётность ЦБ из коробки | Все вендоры | `convay-reporting` покрывает все формы ЦБ с day 1 |
| Конвейер как отдельный продукт (не модуль АБС) | Баланс-Платформа | CONVAY тоже standalone, подключается к любой АБС |
| Decision Engine как core | Баланс-Платформа | `convay-rules` + `convay-scoring` — центральная часть |
| Collection (взыскание) | Диасофт, ЦФТ, GreenData, Баланс-Платформа, Форсайт | Phase 7 |
| Управление залогами и лимитами | Диасофт, ЦФТ, GreenData, R-Style | Phase 7 + `convay-rules` |
| Электронный кредитный комитет | GreenData, Диасофт, ЦФТ | `convay-bpm` human tasks + voting |
| Low-code конфигурация | GreenData, Диасофт (Digital Q) | Rules DSL — бизнес-аналитик меняет правила без кода |
| Быстрое прототипирование | GreenData (5 дней → прототип) | YAML pipeline-as-code: новый продукт за дни |
| In-Memory вычисления | Форсайт | Redis feature store + GOSTDB in-memory |
| Мультиотраслевой (банки, МФО, авто, ритейл) | Баланс-Платформа | Phase 7: embedded lending API для партнёров |
| OCR + верификация документов | Баланс-Платформа | `convay-integration` + external OCR service |
| Domain-driven микросервисы | ГПБ.Тех, АПИКС (ДОМ.РФ) | Наши 14 crates = bounded contexts |
| Микросервисный конвейер с нуля | IT_ONE (кейс для топ-банка) | Валидация нашего подхода — рынок подтверждает |
| ДБО из коробки | R-Style (RS-InterBank) | Phase 7: ЛК заёмщика |
| Зарплатные проекты | Диасофт, ЦФТ | Интеграция для верификации дохода |
| BPMN 2.0 визуальный | GreenData | Phase 1: web-based pipeline editor |
| Цифровой рубль | ЦФТ, R-Style (RS-Digital Ruble) | Phase 7: интеграция с платформой ЦБ |

### Тренды 2024-2026

1. **Импортозамещение** — уход от Oracle/VMware/Red Hat к PG/Podman/Astra Linux
2. **Real-time decisioning** — от минут к секундам, embedded lending требует <1s
3. **ML-first scoring** — gradient boosting как baseline, transformers для транзакционных данных
4. **API-first / Embedded lending** — кредит как сервис для маркетплейсов и финтехов
5. **Alternative data** — поведенческие данные, транзакции, устройства вместо только бюро
6. **Explainable AI** — ЦБ и EU AI Act требуют объяснимости решений
7. **Behavioral biometrics** — непрерывная аутентификация по паттернам поведения

### Где CONVAY в этом ландшафте

```
                    Скорость итераций
                         ▲
                         │
        CONVAY ──────────┤──────── Тинькофф (in-house)
                         │
                         │
        Neoflex ─────────┤──────── Сбер (in-house)
                         │
                         │
        ЦФТ ─────────────┤──────── Альфа (hybrid → in-house)
                         │
                         │
        Диасофт ─────────┤──────── ВТБ (vendor → in-house)
                         │
                         └──────────────────────────────► Производительность
```

CONVAY позиционируется как **"Тинькофф-grade" технология, доступная как продукт** —
для банков, которые хотят уровень топ-5, но не могут содержать 3000 разработчиков.

---

## Стек технологий

| Слой | Технология | Почему |
|------|-----------|--------|
| **Backend** | Rust (axum + tower + tokio) | Безопасность памяти, скорость, предсказуемая latency |
| **Frontend Web** | TypeScript + React 19 + Mantine 7 | Зрелая экосистема, отличные компоненты из коробки |
| **Desktop App** | Rust + Dioxus 0.7 | Один язык с backend, нативная производительность, кроссплатформа |
| **БД основная** | GOSTDB | Импортозамещение, зрелость, ГОСТ-шифрование at rest |
| **БД аналитика** | GOSTDB | Колоночное хранение для отчётности и BI |
| **Очередь сообщений** | NATS JetStream | Rust-native клиент, проще Kafka в 100 раз, persistence, exactly-once |
| **Кэш** | Redis 7 (Dragonfly как альтернатива) | Hot data, rate limiting, session store |
| **ML Scoring** | Python (FastAPI + XGBoost/LightGBM/CatBoost) | Полный ML-стек на Python: training, inference, SHAP, мониторинг дрифта |
| **Документы** | Typst (Rust-native) | Замена LaTeX/FOP/Jasper — генерация PDF за миллисекунды |
| **Crypto (СКЗИ)** | КриптоПро CSP / ViPNet CSP (сертифицированные ФСБ) | ГОСТ 34.12, ГОСТ Р 34.10-2012, TLS 1.3 — через FFI/PKCS#11 к сертифицированным СКЗИ |
| **Infra** | Podman + Kubernetes | Rootless контейнеры, без Docker daemon |
| **Observability** | OpenTelemetry → Grafana stack | Traces, metrics, logs — единый pipeline |
| **CI/CD** | Forgejo / CI | Self-hosted, не зависим от GitHub |

---

## Архитектура

### Высокоуровневая схема

```
                    ┌─────────────────────────────────┐
                    │         Load Balancer            │
                    │        (HAProxy/Envoy)           │
                    └──────────┬──────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
    ┌─────────▼──────┐ ┌──────▼───────┐ ┌──────▼───────┐
    │  Web Frontend  │ │ Desktop App  │ │  Partner API │
    │  React+Mantine │ │   Dioxus     │ │   (REST/gRPC)│
    └─────────┬──────┘ └──────┬───────┘ └──────┬───────┘
              │                │                │
              └────────────────┼────────────────┘
                               │
                    ┌──────────▼──────────────────────┐
                    │       API Gateway (axum)         │
                    │  auth · rate limit · audit log   │
                    └──────────┬──────────────────────┘
                               │
         ┌─────────────────────┼──────────────────────────┐
         │                     │                           │
  ┌──────▼───────┐   ┌────────▼────────┐   ┌─────────────▼──────┐
  │  BPM Engine  │   │  Scoring Engine │   │  Integration Hub   │
  │  (custom)    │   │ (Python ML+rules)│   │  (adapters)        │
  │              │   │                 │   │                    │
  │  Pipeline    │   │  ML Models      │   │  БКИ  ФНС  ФССП   │
  │  Orchestrator│   │  Rule Engine    │   │  СМЭВ  ЕБС  АБС   │
  │  State Machine│  │  Anti-fraud     │   │  Росфинмониторинг  │
  └──────┬───────┘   └────────┬────────┘   └─────────────┬──────┘
         │                     │                           │
         └─────────────────────┼───────────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │     NATS JetStream  │
                    │   (event backbone)  │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
    ┌─────────▼──────┐ ┌──────▼───────┐ ┌──────▼───────┐
    │    GOSTDB      │ │    GOSTDB    │ │    Redis     │
    │  (OLTP + ГОСТ) │ │  (Analytics) │ │  (Cache/Rate)│
    └────────────────┘ └──────────────┘ └──────────────┘
```

### Микросервисы (Rust crates в monorepo)

```
convay/
├── crates/
│   ├── convay-gateway/        # API Gateway — auth, routing, rate limiting, audit
│   ├── convay-bpm/            # BPM Engine — state machine, pipeline orchestrator
│   ├── convay-rules/          # Rules Engine — DSL для бизнес-правил
│   ├── convay-scoring/        # Scoring — Python ML service (FastAPI) + rule-based scoring
│   ├── convay-antifraud/      # Антифрод — device fingerprint, velocity, graph
│   ├── convay-integration/    # Integration Hub — адаптеры к внешним системам
│   ├── convay-documents/      # Document Engine — генерация договоров (Typst)
│   ├── convay-crypto/         # Crypto — FFI к сертифицированным СКЗИ (КриптоПро, ViPNet, PKCS#11)
│   ├── convay-storage/        # Storage — абстракция над GOSTDB (OLTP + Analytics)
│   ├── convay-notify/         # Уведомления — SMS, email, push
│   ├── convay-admin/          # Админка — управление pipeline, правилами, пользователями
│   ├── convay-audit/          # Аудит — immutable log всех действий и решений
│   ├── convay-reporting/      # Отчётность — формы ЦБ РФ, BI-выгрузки
│   └── convay-common/         # Shared types, errors, utils
├── desktop/                   # Dioxus desktop app
├── web/                       # React + Mantine frontend
├── ml/                        # Python ML: training, inference service, monitoring
├── deploy/                    # K8s manifests, Helm charts
├── docs/                      # Документация
└── tests/                     # Integration tests
```

---

## Модули — детальный план

### 1. convay-bpm — Собственный BPM Engine

> Замена Camunda. Конфигурируемый pipeline без BPMN/XML bloat.

**Концепция:** Pipeline-as-Code на собственном DSL (YAML/TOML + Rust macros)

```yaml
# Пример pipeline
pipeline: consumer_loan
version: 3
stages:
  - id: intake
    type: form_validation
    next: pre_scoring

  - id: pre_scoring
    type: scoring
    model: pre_score_v2
    auto_reject_below: 300
    next:
      pass: verification
      reject: rejection

  - id: verification
    type: parallel
    tasks:
      - bki_check
      - fns_check
      - fssp_check
      - rosfinmon_check
    timeout: 30s
    next: scoring

  - id: scoring
    type: scoring
    model: main_score_v7
    next:
      auto_approve: [750, 1000] → contract_generation
      manual_review: [500, 750] → underwriting
      reject: [0, 500] → rejection

  - id: underwriting
    type: human_task
    role: underwriter
    sla: 4h
    escalation: senior_underwriter
    next:
      approve: contract_generation
      reject: rejection

  - id: contract_generation
    type: document
    template: consumer_loan_v3
    sign_type: ПЭП
    next: disbursement

  - id: disbursement
    type: integration
    target: core_banking
    action: create_loan_account
    next: complete
```

**Фичи:**
- Finite State Machine с персистентным состоянием в GOSTDB
- Hot-reload pipeline без рестарта сервиса
- Версионирование pipeline (canary deployment новых версий)
- SLA таймеры с эскалацией
- Параллельное выполнение стадий
- Откат (rollback) на любую стадию
- Полный audit trail каждого перехода

**Реализация:**
```rust
// Core state machine
pub struct PipelineEngine {
    registry: PipelineRegistry,      // все зарегистрированные pipelines
    executor: StageExecutor,         // исполнитель стадий
    state_store: Arc<dyn StateStore>, // GOSTDB backed
    event_bus: NatsClient,           // события переходов
}

pub enum StageResult {
    Complete { output: Value, next: StageId },
    AwaitHuman { task: HumanTask },
    AwaitExternal { request_id: Uuid, timeout: Duration },
    Parallel { tasks: Vec<StageId> },
    Reject { reason: String },
    Error { err: PipelineError, retry: RetryPolicy },
}
```

---

### 2. convay-rules — Rules Engine

> Замена Drools. Декларативные бизнес-правила на собственном DSL.

**DSL синтаксис:**
```
rule "max_debt_burden"
  when
    applicant.monthly_income > 0
    AND total_monthly_payments / applicant.monthly_income > 0.5
  then
    reject("ПДН превышает 50%")
    set risk_flag("high_debt_burden")

rule "age_limit"
  when
    applicant.age < 21 OR applicant.age > 70
  then
    reject("Возраст вне допустимого диапазона")

rule "cross_sell_insurance"
  when
    loan.amount > 500_000
    AND applicant.score > 650
    AND NOT applicant.has_active_insurance
  then
    offer("life_insurance", priority: high)
```

**Реализация:**
- Парсер на `nom` или `pest` (Rust PEG parser)
- Компиляция правил в оптимизированный decision tree
- Rete-подобный алгоритм для эффективного matching
- Версионирование наборов правил
- A/B тестирование правил (champion/challenger)
- UI для бизнес-аналитиков — редактирование правил без кода

---

### 3. convay-scoring — Scoring Engine (Python)

> ML целиком на Python. На Rust — боль. Python ML экосистема зрелая, библиотеки проверены, специалистов в 100x больше.

**Архитектура:**
```
┌─────────────────────────────────────────────────────────────┐
│  Python ML Service (FastAPI / gRPC)                         │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  Training     │  │  Inference   │  │  Monitoring      │  │
│  │              │  │              │  │                  │  │
│  │  XGBoost     │  │  FastAPI     │  │  Drift detection │  │
│  │  LightGBM    │  │  uvicorn     │  │  PSI / KS        │  │
│  │  CatBoost    │  │  async       │  │  Feature importance│ │
│  │  scikit-learn│  │  batching    │  │  Alerting        │  │
│  │              │  │              │  │                  │  │
│  │  MLflow      │  │  Model cache │  │  Grafana metrics │  │
│  │  Optuna      │  │  in memory   │  │                  │  │
│  └──────────────┘  └──────┬───────┘  └──────────────────┘  │
│                           │                                 │
│  ┌──────────────┐  ┌──────▼───────┐  ┌──────────────────┐  │
│  │ Feature Store│  │ Model        │  │  SHAP            │  │
│  │ (Redis)      │  │ Registry     │  │  Explainability  │  │
│  │              │  │ (MLflow)     │  │                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└────────────────────────────┬────────────────────────────────┘
                             │  REST / gRPC
                             ▼
┌────────────────────────────────────────────────────────────┐
│  Rust Backend (convay-bpm → convay-scoring client)         │
│  Тонкий gRPC/REST клиент, retry, circuit breaker, cache   │
└────────────────────────────────────────────────────────────┘
```

**Python стек:**
- **Framework:** FastAPI + uvicorn (async, высокая производительность)
- **ML:** XGBoost, LightGBM, CatBoost, scikit-learn
- **Experiment tracking:** MLflow (self-hosted)
- **Hyperopt:** Optuna
- **Feature engineering:** pandas, polars
- **Explainability:** SHAP, LIME
- **Monitoring:** evidently (drift), prometheus-client (metrics)
- **Serving:** FastAPI REST + gRPC (grpcio) для внутренних вызовов

**Модели:**
- Pre-scoring (быстрый, по анкетным данным) — < 10ms
- Application scoring (полный, с данными БКИ) — < 50ms
- Behavioral scoring (для мониторинга портфеля) — batch
- Anti-fraud scoring (real-time) — < 20ms

**Фичи:**
- Hot-swap моделей: загрузка нового pickle/joblib в memory без рестарта
- Champion/Challenger: % трафика на новую модель, shadow mode
- Feature store — предрасчитанные фичи в Redis, computation на polars
- Мониторинг дрифта: PSI, KS-test, feature distribution alerts (evidently)
- Explainability: SHAP waterfall для каждого решения, хранение в GOSTDB
- Fallback: если Python service недоступен → rule-based scoring в Rust
- Auto-retrain pipeline: scheduled переобучение на свежих данных
- A/B тестирование кредитных политик

**Rust-сторона (convay-scoring crate):**
- Тонкий gRPC/REST клиент к Python service
- Circuit breaker (если ML service down → fallback на rules)
- Response caching (одинаковые запросы за TTL)
- Async batching (группировка запросов)
- Rule-based fallback scoring (только правила, без ML)

---

### 4. convay-crypto — Интеграция с сертифицированными СКЗИ

> Bank-grade security. Только сертифицированные ФСБ средства криптозащиты.
> Сертифицированные СКЗИ через тонкий Rust FFI / PKCS#11 — минимальная прослойка, без Java bloat.

**Принцип:** мы НЕ пишем свою криптографию. Мы делаем тонкий Rust FFI-слой
к сертифицированным СКЗИ (КриптоПро, ViPNet, Signal-COM и др.), который обеспечивает
ergonomic API для остальных crates.

**Поддерживаемые СКЗИ:**

| СКЗИ | Сертификация | Интерфейс | Назначение |
|------|-------------|-----------|-----------|
| **КриптоПро CSP 5.0** | ФСБ КС1-КС3 | PKCS#11, CryptoAPI | Основной: шифрование, подписи, TLS |
| **КриптоПро JCP** | ФСБ КС1-КС2 | JCA/JCE (не нужен, нет Java) | — |
| **ViPNet CSP 4.x** | ФСБ КС1-КС3 | PKCS#11, CryptoAPI | Альтернативный провайдер |
| **Signal-COM CSP** | ФСБ КС1-КС2 | PKCS#11 | Бюджетная альтернатива |
| **Рутокен ЭЦП 3.0** | ФСБ КС1 | PKCS#11 | Аппаратные токены (USB) |
| **JaCarta-2 ГОСТ** | ФСБ КС1-КС2 | PKCS#11 | Аппаратные токены (USB/смарткарта) |
| **HSM CryptoPro** | ФСБ КВ2 | PKCS#11, проприетарный | Серверные ключи, высший уровень |

**Архитектура crypto-слоя:**

```
┌───────────────────────────────────────────────┐
│  convay-crypto (Rust)                         │
│                                               │
│  ┌─────────────────────────────────────────┐  │
│  │  Unified Crypto API (trait CryptoProvider)│ │
│  │                                          │ │
│  │  encrypt() / decrypt()                   │ │
│  │  sign() / verify()                       │ │
│  │  hash()                                  │ │
│  │  tls_connector() / tls_acceptor()        │ │
│  │  generate_key() / rotate_key()           │ │
│  └─────────┬───────────┬───────────┬────────┘ │
│            │           │           │           │
│  ┌─────────▼──┐ ┌──────▼─────┐ ┌──▼────────┐  │
│  │ CryptoPro  │ │  ViPNet    │ │  PKCS#11  │  │
│  │ FFI Bridge │ │ FFI Bridge │ │  Generic  │  │
│  │            │ │            │ │ (Рутокен, │  │
│  │ libcapi20  │ │ libvipnet  │ │  JaCarta)  │ │
│  └─────────┬──┘ └──────┬─────┘ └──┬────────┘  │
│            │           │          │            │
└────────────┼───────────┼──────────┼────────────┘
             │           │          │
     ┌───────▼───┐ ┌─────▼────┐ ┌──▼──────┐
     │КриптоПро  │ │ViPNet CSP│ │USB-токен│
     │CSP 5.0    │ │4.x       │ │(PKCS#11)│
     └───────────┘ └──────────┘ └─────────┘
```

**Rust FFI к КриптоПро:**

```rust
/// Unified trait — все СКЗИ реализуют один интерфейс
#[async_trait]
pub trait CryptoProvider: Send + Sync {
    /// Имя провайдера ("CryptoPro CSP 5.0", "ViPNet CSP 4.4", ...)
    fn name(&self) -> &str;
    /// Класс защиты (КС1, КС2, КС3, КВ1, КВ2)
    fn protection_class(&self) -> ProtectionClass;

    // --- Шифрование (ГОСТ 34.12 / 34.13) ---
    fn encrypt(&self, key: &KeyHandle, plaintext: &[u8]) -> Result<Vec<u8>>;
    fn decrypt(&self, key: &KeyHandle, ciphertext: &[u8]) -> Result<Vec<u8>>;

    // --- ЭЦП (ГОСТ 34.10-2012) ---
    fn sign(&self, key: &KeyHandle, data: &[u8]) -> Result<Signature>;
    fn verify(&self, cert: &Certificate, data: &[u8], sig: &Signature) -> Result<bool>;

    // --- Хеширование (ГОСТ 34.11-2012 Стрибог) ---
    fn hash(&self, data: &[u8], bits: HashBits) -> Result<Vec<u8>>;

    // --- TLS (ГОСТ cipher suites) ---
    fn tls_connector(&self, config: &TlsConfig) -> Result<GostTlsConnector>;
    fn tls_acceptor(&self, config: &TlsConfig) -> Result<GostTlsAcceptor>;

    // --- Ключи ---
    fn generate_key(&self, params: &KeyGenParams) -> Result<KeyHandle>;
    fn import_key(&self, container: &[u8], password: &str) -> Result<KeyHandle>;
    fn export_public(&self, key: &KeyHandle) -> Result<Vec<u8>>;
}

/// КриптоПро CSP через CryptoAPI / PKCS#11 FFI
pub struct CryptoProProvider {
    pkcs11_ctx: Pkcs11Context,   // dlopen("libcapi20.so") / ("crypt32.dll")
    slot_id: u64,
}

/// ViPNet CSP через PKCS#11
pub struct ViPNetProvider {
    pkcs11_ctx: Pkcs11Context,
    slot_id: u64,
}

/// Аппаратный токен (Рутокен, JaCarta) через PKCS#11
pub struct TokenProvider {
    pkcs11_ctx: Pkcs11Context,
    slot_id: u64,
    pin: SecureString,
}
```

**ГОСТ TLS между микросервисами:**

```
Вариант 1: КриптоПро Stunnel (ГОСТ TLS-терминация)
┌──────────┐    ГОСТ TLS    ┌──────────┐    plain    ┌──────────┐
│ Service A├───────────────►│ Stunnel  ├────────────►│ Service B│
└──────────┘                └──────────┘             └──────────┘

Вариант 2: Прямой ГОСТ TLS через FFI (предпочтительный)
┌──────────────────┐    ГОСТ TLS (КриптоПро)    ┌──────────────────┐
│ Service A        ├───────────────────────────►│ Service B        │
│ convay-crypto    │                            │ convay-crypto    │
│ GostTlsConnector │                            │ GostTlsAcceptor  │
└──────────────────┘                            └──────────────────┘
```

**Уровни защиты:**

```
┌─────────────────────────────────────────────────┐
│  Application Layer                              │
│  Per-field encryption ПДн через КриптоПро CSP   │
│  (ФИО, паспорт, доход — ГОСТ 34.12 Кузнечик)   │
├─────────────────────────────────────────────────┤
│  Transport Layer                                │
│  ГОСТ TLS 1.3 (КриптоПро / ViPNet)             │
│  mTLS между всеми микросервисами                │
├─────────────────────────────────────────────────┤
│  Storage Layer                                  │
│  GOSTDB — шифрование at rest через СКЗИ         │
├─────────────────────────────────────────────────┤
│  Key Management                                 │
│  HSM (КриптоПро HSM, сертификация КВ2)          │
│  Аппаратные токены (Рутокен/JaCarta) для юзеров │
│  Key rotation каждые 90 дней (автоматическая)   │
├─────────────────────────────────────────────────┤
│  Certificate Authority                          │
│  Внутренний CA на КриптоПро УЦ 2.0              │
│  CRL/OCSP для отзыва сертификатов               │
└─────────────────────────────────────────────────┘
```

**Политики:**
- Все ПДн (ФИО, паспорт, адрес, доход) — шифрование at rest и in transit через сертифицированные СКЗИ
- Ключи шифрования — в HSM (КриптоПро HSM, КВ2), никогда в коде/конфиге
- Audit log подписывается УКЭП (ГОСТ 34.10 через КриптоПро) — защита от подделки
- Сертификаты — внутренний CA (КриптоПро УЦ 2.0), CRL + OCSP
- Класс защиты КС3 для серверных компонентов, КС1 для клиентских
- Подключаемость: банк выбирает СКЗИ (КриптоПро / ViPNet / Signal-COM) — мы поддерживаем все через единый trait

---

### 5. convay-integration — Integration Hub

**Внешние системы:**

| Система | Протокол | Данные |
|---------|----------|--------|
| НБКИ | SOAP/REST | Кредитная история |
| ОКБ (Эквифакс) | SOAP | Кредитная история |
| Скоринг Бюро | REST | Скоринг бюро |
| ФНС | СМЭВ 3.0 (SOAP) | Доходы, ИНН |
| ФССП | REST | Исполнительные производства |
| Росфинмониторинг | СМЭВ | Чёрные списки |
| ЕБС | REST + биометрия | Биометрическая верификация |
| ЕСИА (Госуслуги) | OAuth 2.0 / SAML | Аутентификация, данные паспорта |
| АБС (Core Banking) | REST/gRPC | Открытие счёта, выдача |
| SMS-шлюзы | REST | OTP, уведомления |
| DaData | REST | Стандартизация адресов, ФИО |

**Паттерн адаптера:**
```rust
#[async_trait]
pub trait IntegrationAdapter: Send + Sync {
    fn system_id(&self) -> &str;
    async fn execute(&self, request: AdapterRequest) -> Result<AdapterResponse>;
    fn timeout(&self) -> Duration;
    fn retry_policy(&self) -> RetryPolicy;
    fn circuit_breaker(&self) -> &CircuitBreaker;
}

// Каждая интеграция — отдельный адаптер
pub struct NbkiAdapter { /* ... */ }
pub struct FnsSmevAdapter { /* ... */ }
pub struct FsspAdapter { /* ... */ }
```

**Устойчивость:**
- Circuit breaker на каждый внешний сервис
- Retry с exponential backoff
- Fallback-стратегии (кэш, альтернативный источник)
- Timeout enforcement
- Bulkhead pattern — изоляция пулов соединений

---

### 6. convay-documents — Document Engine

> Замена FOP/JasperReports. Генерация PDF через Typst.

**Почему Typst:**
- Написан на Rust — нативная интеграция
- Генерация PDF за ~50ms (vs секунды у FOP)
- Шаблоны читаемые, не XML-ад
- Поддержка кириллицы из коробки

**Шаблон договора (Typst):**
```typst
#import "bank_template.typ": *

#show: bank_document.with(
  title: "Кредитный договор",
  number: contract.number,
  date: contract.date,
)

= Кредитный договор № #contract.number

*Кредитор:* #bank.full_name, лицензия ЦБ РФ № #bank.license \
*Заёмщик:* #borrower.full_name, паспорт #borrower.passport

== 1. Предмет договора

Кредитор предоставляет Заёмщику кредит в размере
*#format_money(loan.amount)* (#spell_amount(loan.amount))
сроком на *#loan.term_months месяцев* под *#loan.rate%* годовых.

Полная стоимость кредита (ПСК): *#loan.psk%* годовых.

== 2. График платежей

#payment_schedule_table(loan.schedule)

#v(2cm)
#signature_block(bank, borrower)
```

**Типы документов:**
- Кредитный договор
- Индивидуальные условия
- График платежей
- Согласие на обработку ПДн
- Анкета заёмщика
- Уведомления (просрочка, изменение ставки)
- Отчёты для ЦБ РФ

---

### 7. convay-audit — Immutable Audit Log

**Требования ГОСТ Р 57580.1:**
- Каждое действие логируется
- Логи неизменяемы (append-only)
- Цифровая подпись цепочки записей (blockchain-like)

```rust
pub struct AuditEntry {
    pub id: Uuid,
    pub timestamp: DateTime<Utc>,
    pub actor: Actor,           // user, system, external
    pub action: AuditAction,    // что сделано
    pub entity: EntityRef,      // над чем (заявка, договор, ...)
    pub details: Value,         // детали
    pub prev_hash: [u8; 32],   // Стрибог-256 хеш предыдущей записи
    pub signature: Vec<u8>,     // ГОСТ 34.10 подпись
}
```

**Хранение:** append-only таблица в GOSTDB + аналитический движок GOSTDB для поиска.

---

### 8. Web Frontend (React + Mantine)

**Основные интерфейсы:**

| Экран | Роль | Описание |
|-------|------|----------|
| Dashboard | Все | KPI, воронка заявок, SLA мониторинг |
| Заявки | Оператор | Список заявок, фильтры, статусы |
| Карточка заявки | Оператор/Андеррайтер | Полная информация, history, документы |
| Андеррайтинг | Андеррайтер | Очередь на ручной review, принятие решения |
| Pipeline Editor | Админ | Визуальный редактор pipeline (drag & drop) |
| Rules Editor | Бизнес-аналитик | Редактирование правил скоринга |
| Отчётность | Менеджер | Дашборды, выгрузки, отчёты ЦБ |
| Администрирование | IT | Пользователи, роли, настройки, мониторинг |

**Технологии:**
- React 19 + TypeScript 5
- Mantine 7 — UI kit (таблицы, формы, модалки, графики)
- TanStack Query — серверное состояние
- TanStack Router — маршрутизация
- Recharts / Mantine Charts — визуализация
- React Hook Form + Zod — формы + валидация

---

### 9. Desktop App (Dioxus)

**Зачем desktop:**
- Работа в отделениях банка — не всегда стабильный интернет
- Offline-mode для заполнения заявок
- Интеграция с локальным оборудованием (сканер, КриптоПро токен, камера)
- Повышенная безопасность — нет browser attack surface

**Фичи:**
- Синхронизация с сервером при появлении сети
- Локальный кэш заявок (SQLite + ГОСТ шифрование)
- Поддержка USB-токенов КриптоПро через PKCS#11
- Сканирование документов + OCR
- Автообновление (delta updates)

---

## Безопасность — ГОСТ Р 57580.1 Compliance

### Уровни защиты

```
┌────────────────────────────────────────────────┐
│  1. Network Security                           │
│  - mTLS между всеми сервисами (ГОСТ TLS)      │
│  - Network policies в K8s                      │
│  - WAF на входе                                │
│  - DDoS protection                             │
├────────────────────────────────────────────────┤
│  2. Authentication & Authorization             │
│  - OAuth 2.0 + OpenID Connect (self-hosted)    │
│  - MFA обязательный (TOTP + push)              │
│  - RBAC + ABAC (attribute-based)               │
│  - Session management с hardware binding       │
├────────────────────────────────────────────────┤
│  3. Data Protection                            │
│  - ГОСТ шифрование at rest и in transit        │
│  - Per-field encryption для ПДн                │
│  - Data masking в логах и UI                   │
│  - HSM для ключей                              │
├────────────────────────────────────────────────┤
│  4. Application Security                       │
│  - Input validation на всех границах           │
│  - SQL injection protection (sqlx compile-time)│
│  - CSRF/XSS protection                         │
│  - Rate limiting                               │
│  - Content Security Policy                     │
├────────────────────────────────────────────────┤
│  5. Audit & Monitoring                         │
│  - Immutable audit log (подпись ГОСТ 34.10)    │
│  - SIEM интеграция                             │
│  - Anomaly detection                           │
│  - Real-time alerting                          │
└────────────────────────────────────────────────┘
```

### Anti-fraud система

- Device fingerprinting (browser + device)
- Velocity checks (частота заявок с одного устройства/IP)
- Graph analysis (связи между заявками)
- Геолокация vs заявленный адрес
- Проверка фото документов (liveness detection)
- Мониторинг сессий (behavioral biometrics)

---

## Соответствие регуляторике

| Требование | Как реализуем |
|-----------|---------------|
| **353-ФЗ** (О потребкредите) | Расчёт ПСК по формуле ЦБ, стандартная форма ИУ, cooling-off period |
| **115-ФЗ** (AML) | Автоматическая проверка списков, идентификация, STR reporting |
| **152-ФЗ** (ПДн) | Per-field encryption, consent management, data retention policies |
| **254-П / 590-П** (Резервы) | Автоматический расчёт РВПС, категории качества |
| **672-П** (БКИ отчётность) | Автоматическая выгрузка в формате ЦБ в течение 5 рабочих дней |
| **ГОСТ Р 57580.1** (ИБ) | Полное покрытие — crypto, audit, access control, monitoring |
| **683-П** (Безопасность) | Оценка соответствия, тестирование на проникновение |
| **63-ФЗ** (Электронная подпись) | ПЭП для заёмщика, УКЭП для банка через КриптоПро |

---

## План разработки (детальный)

### Phase 0: Foundation (2 месяца)

**Цель:** Рабочий скелет — компилируется, запускается, деплоится. Все crates созданы, CI зелёный.

**Неделя 1-2: Monorepo & Infra**
- [ ] Cargo workspace с 14 crates (все пустые, но компилируются)
- [ ] `convay-common` — Error enum, Result type, базовые трейты (`Entity`, `Repository`, `Service`)
- [ ] pnpm workspace для web/
- [ ] Forgejo CI pipeline: `cargo clippy`, `cargo test`, `cargo audit`, `pnpm lint`
- [ ] Docker-compose: GOSTDB + NATS + Redis + Forgejo
- [ ] Makefile / justfile с командами: `dev`, `test`, `build`, `lint`, `migrate`

**Неделя 3-4: Crypto Foundation (FFI к сертифицированным СКЗИ)**
- [ ] `convay-crypto` — trait `CryptoProvider` (единый интерфейс для всех СКЗИ):
  - PKCS#11 FFI обёртка (`dlopen` → `C_Initialize` → `C_FindObjects` → ...)
  - КриптоПро CSP 5.0 backend (через PKCS#11 / CryptoAPI)
  - Шифрование: ГОСТ 34.12 Кузнечик (через КриптоПро CSP)
  - ЭЦП: ГОСТ 34.10-2012 (через СКЗИ)
  - Хеш: ГОСТ 34.11-2012 Стрибог (через СКЗИ)
- [ ] ГОСТ TLS: интеграция с КриптоПро TLS / stunnel-gost
- [ ] Key management: работа с контейнерами КриптоПро, ротация через PKCS#11
- [ ] Поддержка аппаратных токенов: Рутокен ЭЦП 3.0, JaCarta-2 ГОСТ
- [ ] Тесты: шифрование/подпись/верификация через реальный КриптоПро CSP

**Неделя 5-6: Storage Layer**
- [ ] `convay-storage` — GOSTDB schema v1:
  - Таблицы: `applications`, `borrowers`, `documents`, `audit_log`, `pipeline_states`
  - Миграции (refinery или собственный миграtor)
  - Repository trait + GOSTDB implementation
  - Connection pool (deadpool или bb8)
- [ ] Compile-time SQL validation (sqlx-подобный подход или query builder)

**Неделя 7-8: Gateway & Web Skeleton**
- [ ] `convay-gateway` — axum router:
  - Health check endpoints (`/health`, `/ready`, `/metrics`)
  - JWT auth middleware (ГОСТ-подписанные токены)
  - Rate limiter (tower middleware + Redis backend)
  - Request ID propagation (OpenTelemetry)
  - CORS, security headers
- [ ] Web skeleton:
  - Vite + React 19 + TypeScript 5 + Mantine 7
  - TanStack Router с layout'ами
  - Auth flow (login page → JWT → protected routes)
  - Mantine theme + шрифты + базовый layout (sidebar + header + content)

**Deliverable Phase 0:** Приложение запускается, пользователь логинится, видит пустой dashboard. Все данные шифруются, CI зелёный.

---

### Phase 1: BPM Core — Сердце Конвейера (3 месяца)

**Цель:** Заявка проходит полный lifecycle от создания до решения (approve/reject). Человеческие задачи работают.

**Месяц 1: Pipeline Engine**
- [ ] Pipeline DSL parser (YAML → Rust structs):
  - Stage types: `form_validation`, `scoring`, `parallel`, `human_task`, `integration`, `document`, `condition`
  - Transition logic: `next` с условиями
  - Timeout & SLA definition
- [ ] State Machine core:
  - `PipelineEngine::advance(application_id, event)` — основной метод
  - Persistent state в GOSTDB (таблица `pipeline_states`)
  - Event sourcing: каждый переход — event в NATS
  - Idempotent transitions (защита от дублей)
- [ ] Pipeline Registry:
  - Hot-reload pipeline definitions без рестарта
  - Версионирование: новые заявки идут на новую версию, старые дорабатывают на своей
  - Validation: проверка pipeline на ацикличность, достижимость всех стадий

**Месяц 2: Rules Engine + Human Tasks**
- [ ] `convay-rules` DSL:
  - Грамматика на `pest` (PEG parser):
    ```
    rule = { "rule" ~ STRING ~ "{" ~ when_block ~ then_block ~ "}" }
    when_block = { "when" ~ condition+ }
    then_block = { "then" ~ action+ }
    condition = { expr ~ ("AND" | "OR") ~ expr }
    ```
  - Компилятор: DSL → Decision Tree → optimized evaluator
  - Runtime: evaluate(context: &Value) → Vec<Action>
  - Версионирование rule sets (rule_set_v1, rule_set_v2...)
- [ ] Human Task система:
  - Очередь задач на андеррайтера (GOSTDB таблица `human_tasks`)
  - Назначение по ролям (round-robin, load-based, manual)
  - SLA таймеры: предупреждение → эскалация → auto-reject
  - Lock mechanism: задача захвачена одним андеррайтером
- [ ] `convay-audit` v1:
  - Append-only запись всех событий
  - Цепочка хешей (Стрибог-256)
  - ЭЦП каждой записи (ГОСТ 34.10)

**Месяц 3: Web UI + API**
- [ ] API endpoints:
  - `POST /api/applications` — создание заявки
  - `GET /api/applications/:id` — карточка заявки
  - `GET /api/applications` — список с фильтрами, пагинацией, сортировкой
  - `POST /api/applications/:id/advance` — ручной переход стадии
  - `GET /api/tasks` — очередь задач андеррайтера
  - `POST /api/tasks/:id/complete` — завершение задачи (approve/reject + комментарий)
  - WebSocket: real-time обновления статуса заявки
- [ ] Web UI:
  - **Dashboard**: воронка заявок (Sankey diagram), KPI карточки, SLA heatmap
  - **Список заявок**: Mantine DataTable с фильтрами, full-text search
  - **Карточка заявки**: timeline стадий, данные заёмщика, документы, history
  - **Андеррайтинг**: очередь задач, карточка для review, кнопки approve/reject
- [ ] Тесты:
  - Unit: state machine transitions, rule evaluation
  - Integration: полный pipeline flow (create → scoring → underwriting → approve)
  - E2E: Playwright тесты web UI

**Deliverable Phase 1:** Заявка создаётся через UI, проходит стадии, андеррайтер видит очередь и принимает решение. Полный audit trail.

---

### Phase 2: Scoring & Integration — Мозг Конвейера (3 месяца)

**Цель:** ML-скоринг работает в real-time. Интеграции с БКИ (mock → sandbox). Anti-fraud базовый.

**Месяц 1: Scoring Engine**
- [ ] Python Scoring Service (FastAPI + gRPC):
  - FastAPI app с uvicorn (async, multi-worker)
  - gRPC endpoint для внутренних вызовов из Rust backend
  - Model loading: pickle/joblib → in-memory, hot-reload
  - Latency budget: < 10ms pre-score, < 50ms full score
- [ ] Feature Store (Python + Redis):
  - Feature definitions (schema): имя, тип, источник, TTL
  - Redis-backed hot features (предрасчитанные, polars computation)
  - GOSTDB-backed cold features (исторические)
  - Feature computation pipeline: raw data → polars → Redis
- [ ] Model Registry (MLflow self-hosted):
  - Хранение моделей с метаданными (версия, метрики, автор, дата)
  - Champion/Challenger: % трафика на новую модель
  - Shadow mode: новая модель скорит, но результат не влияет на решение
  - Rollback: мгновенный откат на предыдущую модель
- [ ] Scoring API (Python FastAPI → Rust proxy):
  - Python: `POST /ml/pre-score`, `POST /ml/full-score`, `GET /ml/explain/:id`
  - Rust proxy: `POST /api/scoring/*` → circuit breaker → Python service
  - Fallback: если Python down → rule-based scoring в Rust

**Месяц 2: Integration Hub**
- [ ] Adapter framework:
  - Base trait `IntegrationAdapter` (execute, timeout, retry, circuit_breaker)
  - Circuit breaker (tower middleware): closed → open → half-open
  - Retry: exponential backoff + jitter
  - Timeout enforcement: per-adapter configurable
  - Bulkhead: отдельный connection pool per external system
  - Response caching: TTL-based для некритичных запросов
- [ ] Адаптеры (mock → sandbox → prod):
  - **НБКИ** (SOAP + REST): кредитная история, скор бюро
  - **ОКБ** (SOAP): кредитная история
  - **ФНС** (СМЭВ 3.0): доход по ИНН, верификация данных
  - **ФССП** (REST): исполнительные производства
  - **Росфинмониторинг** (СМЭВ): проверка чёрных списков (115-ФЗ)
  - **ЕСИА** (OAuth 2.0): аутентификация через Госуслуги
  - **DaData** (REST): стандартизация ФИО, адресов, ИНН
- [ ] СМЭВ 3.0 клиент:
  - XML подпись (XMLDSig с ГОСТ)
  - SOAP envelope builder
  - Async request/response (СМЭВ polling pattern)

**Месяц 3: Anti-fraud + ML Pipeline**
- [ ] `convay-antifraud`:
  - Device fingerprinting: browser (canvas, WebGL, fonts) + mobile (device ID)
  - Velocity checks: N заявок с одного device/IP/phone за период
  - Geo-analysis: IP geolocation vs указанный адрес
  - Document verification: OCR паспорта → проверка MRZ, сверка с ЕСИА
  - Risk signals aggregation → fraud score
- [ ] ML Pipeline (Python, `/ml/`):
  - Data extraction: GOSTDB → Parquet → feature engineering (polars)
  - Model training: XGBoost, LightGBM, CatBoost + Optuna hyperopt
  - Model validation: KS, Gini, PSI, Feature importance, SHAP
  - Export: pickle/joblib → MLflow Model Registry → hot-reload в scoring service
  - Inference service: FastAPI + uvicorn, gRPC для Rust backend
  - Drift monitoring: evidently → Prometheus → Grafana alerts
  - Jupyter notebooks для EDA и экспериментов
  - MLflow tracking (self-hosted) для экспериментов
- [ ] Web UI updates:
  - Scoring detail view: score, top factors, SHAP waterfall chart
  - Integration status: green/yellow/red per external system
  - Anti-fraud alerts: подозрительные заявки с визуализацией сигналов

**Deliverable Phase 2:** Заявка автоматически скорится ML-моделью, проверяется по БКИ (mock), fraud detection работает. Champion/challenger для моделей.

---

### Phase 3: Documents & Notifications (2 месяца)

**Цель:** Автоматическая генерация всех документов. Подписание ЭЦП. Уведомления по всем каналам.

**Месяц 1: Document Engine**
- [ ] Typst интеграция:
  - Typst compiler как Rust библиотека (не CLI)
  - Template registry: загрузка, версионирование, preview
  - Data binding: Rust struct → Typst variables → PDF
  - Генерация за < 100ms per document
- [ ] Шаблоны (Typst):
  - Кредитный договор (353-ФЗ compliant)
  - Индивидуальные условия кредита (стандартная табличная форма ЦБ)
  - График платежей (аннуитет + дифференцированный)
  - Согласие на обработку ПДн (152-ФЗ)
  - Согласие на запрос кредитной истории
  - Анкета-заявление заёмщика
  - Информационный лист (ПСК)
- [ ] ЭЦП подписание:
  - ПЭП (простая) — SMS-код + согласие = подпись заёмщика
  - УКЭП (усиленная квалифицированная) — КриптоПро CSP через PKCS#11 FFI
  - Подпись встраивается в PDF (PAdES-формат)
  - Verification: проверка подписи при открытии

**Месяц 2: Notifications + Document UI**
- [ ] `convay-notify`:
  - SMS: интеграция с шлюзами (SMS Aero, SMSC.ru) + отправка OTP
  - Email: SMTP + шаблоны (Typst или MJML)
  - Push: FCM (Firebase) + APNS через универсальный API
  - In-app: WebSocket уведомления в web UI
  - Template engine: переменные в шаблонах ({borrower.name}, {loan.amount})
  - Delivery tracking: статусы доставки, retry для failed
  - Throttling: не больше N сообщений клиенту в день
- [ ] Web UI:
  - Document viewer: preview PDF в браузере
  - Подписание flow: просмотр → SMS-код → подпись → скачивание
  - Шаблоны админка: CRUD шаблонов, preview с test data
  - История уведомлений по заявке

**Deliverable Phase 3:** Договор генерируется автоматически, подписывается ЭЦП. Клиент получает SMS/email на каждом этапе.

---

### Phase 4: Desktop App & Offline (2 месяца)

**Цель:** Десктоп-приложение для операторов отделений с offline-режимом.

**Месяц 1: Dioxus Desktop Core**
- [ ] Dioxus 0.7 app structure:
  - Shared UI components (формы, таблицы, карточки) — общий код с web где возможно
  - Native window management (system tray, notifications)
  - Local storage: embedded GOSTDB или SQLite с ГОСТ-шифрованием
  - Auth: login → JWT → secure token storage (OS keychain)
- [ ] Основные экраны:
  - Создание заявки (полная анкета с валидацией)
  - Список заявок (с поиском и фильтрами)
  - Карточка заявки (timeline, данные, документы)
  - Андеррайтинг (если роль позволяет)
- [ ] Hardware integration:
  - Сканер документов (TWAIN/SANE API через FFI)
  - Веб-камера (фото заёмщика, фото документа)
  - USB-токен КриптоПро (PKCS#11 для УКЭП)

**Месяц 2: Offline + Sync + Updater**
- [ ] Offline mode:
  - Локальный кэш справочников (продукты, тарифы, правила)
  - Создание заявок offline → queue на отправку
  - Conflict resolution при синхронизации (last-write-wins + manual review)
  - Индикатор: online/offline/syncing
- [ ] Sync engine:
  - Bidirectional sync с сервером через NATS или REST
  - Delta sync: только изменения, не полный dump
  - Encryption: локальные данные зашифрованы Кузнечиком, ключ из пароля (PBKDF2/Argon2)
- [ ] Auto-updater:
  - Delta updates (binary diff, не полный перекачивание)
  - Signature verification (ГОСТ 34.10) перед установкой
  - Rollback при ошибке обновления
  - Mandatory updates для security patches

**Deliverable Phase 4:** Оператор в отделении работает через нативное приложение. При потере сети — продолжает заполнять заявки, данные синхронизируются при восстановлении.

---

### Phase 5: Analytics, Reporting & Compliance (2 месяца)

**Цель:** Полная отчётность ЦБ РФ. BI-дашборды. Калькуляторы ПСК/РВПС.

**Месяц 1: Regulatory Compliance**
- [ ] ПСК калькулятор:
  - Точная формула по методике ЦБ (353-ФЗ, Указание 2008-У)
  - Учёт всех платежей: процент, комиссии, страховки, допуслуги
  - Проверка лимитов ПСК (ежеквартальные значения ЦБ)
  - Unit тесты на примерах из методических рекомендаций ЦБ
- [ ] РВПС калькулятор (254-П / 590-П):
  - Категории качества ссуд (I-V)
  - Расчёт резервов с учётом обеспечения
  - Batch пересчёт портфеля
- [ ] БКИ отчётность (672-П):
  - Формирование выгрузки в формате ЦБ
  - Автоматическая отправка в НБКИ/ОКБ в течение 5 рабочих дней
  - Квитирование (подтверждение приёма)
- [ ] Формы ЦБ:
  - 0409115 (информация о качестве активов)
  - 0409117 (данные о крупных кредитах)
  - 0409125 (сведения об активах и пассивах)
  - XML-генерация в формате, требуемом ЦБ

**Месяц 2: Analytics & BI**
- [ ] GOSTDB аналитический движок:
  - ETL pipeline: OLTP → аналитическая схема
  - Materialized views для частых запросов
  - Retention policies для исторических данных
- [ ] BI дашборды (Web):
  - **Воронка конверсии**: заявка → одобрение → выдача (с разбивкой по каналам/продуктам)
  - **Портфель**: объём, просрочка, NPL ratio, vintage analysis
  - **Скоринг**: Gini/KS по моделям, drift monitoring, feature importance
  - **Операционная эффективность**: время обработки, SLA compliance, нагрузка андеррайтеров
  - **Антифрод**: fraud rate, false positive rate, top fraud patterns
- [ ] Export:
  - Excel/CSV выгрузки
  - Scheduled reports (email рассылка)
  - API для внешних BI-инструментов (Grafana, Superset)

**Deliverable Phase 5:** Все отчёты ЦБ формируются автоматически. Менеджмент видит real-time дашборды по портфелю и операциям.

---

### Phase 6: Hardening & Production (2 месяца)

**Цель:** Production-ready. Пентест пройден. Нагрузка выдерживается. DR протестирован.

**Месяц 1: Security Hardening**
- [ ] Пентест (внешний или внутренний):
  - OWASP Top 10 проверка
  - API security testing (fuzzing, injection, auth bypass)
  - Infrastructure security (K8s, network, secrets)
  - Social engineering vectors (если в scope)
- [ ] ГОСТ Р 57580.1 self-assessment:
  - Чеклист по всем разделам стандарта
  - Устранение gaps
  - Подготовка документации для аудита
- [ ] Security features финализация:
  - Secrets rotation automation
  - Intrusion detection rules
  - SIEM интеграция (syslog/CEF format)
  - Incident response runbooks

**Месяц 2: Performance & Reliability**
- [ ] Нагрузочное тестирование:
  - Target: 10K+ заявок/мин sustained
  - Latency targets: p50 < 50ms, p99 < 200ms (scoring, Python service)
  - Инструменты: k6, Locust, custom Rust load generator
  - Profiling: flamegraphs, memory analysis
- [ ] Disaster Recovery:
  - GOSTDB replication + automatic failover
  - NATS cluster (3 nodes minimum)
  - Redis Sentinel
  - Backup strategy: RPO < 1 min, RTO < 15 min
  - DR drill: полное восстановление из backup
- [ ] Production deployment:
  - K8s manifests / Helm charts финализация
  - Rolling update strategy
  - Health checks, liveness/readiness probes
  - Monitoring dashboards (Grafana): latency, errors, throughput, saturation
  - Alerting rules: PagerDuty/Telegram integration
  - Runbooks для on-call

**Deliverable Phase 6:** Система в production. SLA 99.95%. Пентест пройден. DR протестирован.

---

### Phase 7: Advanced Features (ongoing)

> Post-launch фичи, которые отличают лидеров от остальных.

- [ ] **Embedded Lending API** — кредит-как-сервис для маркетплейсов и финтехов
- [ ] **Open Banking** — получение данных из других банков (с согласия клиента)
- [ ] **Behavioral Scoring** — транзакционные паттерны через LSTM/Transformer модели
- [ ] **Behavioral Biometrics** — continuous auth по паттернам ввода, движениям мыши
- [ ] **Graph Fraud Detection** — Neo4j-подобный анализ связей между заявками
- [ ] **Psychometric Scoring** — опросник как дополнительный сигнал
- [ ] **Auto-ML Pipeline** — автоматический поиск лучшей модели и деплой
- [ ] **A/B тестирование кредитных политик** — ставка, лимит, условия → impact на дефолтность
- [ ] **Collection Module** — автоматизация взыскания (soft → hard → legal) *(учтено из Диасофт)*
- [ ] **Управление лимитами** — per-borrower, per-group, per-product лимиты *(учтено из Диасофт)*
- [ ] **Зарплатные проекты** — интеграция с зарплатными организациями для верификации дохода *(учтено из Диасофт)*
- [ ] **Marketplace** — витрина кредитных продуктов для клиента с персональными офферами
- [ ] **Mobile SDK** — встраиваемый модуль для партнёрских приложений
- [ ] **Корпоративное кредитование** — расширение на ЮЛ: гарантии, кредитные линии, овердрафты *(учтено из Диасофт)*
- [ ] **Сейфовые ячейки & залоговый учёт** — управление обеспечением *(учтено из Диасофт)*

**Итого: ~16 месяцев до production-ready (Phase 0-6), Phase 7 — непрерывное развитие**

---

## Команда (минимальная)

| Роль | Кол-во | Фокус |
|------|--------|-------|
| Rust Backend | 4 | BPM, scoring, integration, crypto |
| TypeScript Frontend | 2 | Web + Dioxus UI components |
| ML Engineer | 1 | Модели скоринга, антифрод |
| DevOps/SRE | 1 | Infra, CI/CD, мониторинг |
| QA | 1 | Автотесты, нагрузочное тестирование |
| Product/BA | 1 | Требования, регуляторика, pipeline design |
| **Итого** | **10** | |

---

## Конкурентные преимущества

1. **Rust** — нет GC pauses, memory safety без компромиссов, предсказуемая latency
2. **Полный контроль** — нет vendor lock-in (Camunda, Oracle, etc.)
3. **Скорость** — scoring decision < 50ms (Python ML) vs 200-1000ms у вендоров
4. **Сертифицированные СКЗИ** — КриптоПро/ViPNet через Rust FFI, чистая интеграция без Java-прослоек
5. **GOSTDB** — своя БД с ГОСТ-шифрованием на уровне движка, OLTP + Analytics в одном
6. **Импортозамещение** — весь стек свой, ноль иностранных лицензий
7. **Единый язык** — backend + desktop + crypto + БД = Rust, проще нанимать и онбордить
8. **Typst вместо Jasper** — генерация документов в 100x быстрее
9. **NATS вместо Kafka** — проще в эксплуатации, меньше ресурсов, та же надёжность
10. **Desktop (Dioxus)** — offline-capable нативное приложение, а не тормозной Electron
