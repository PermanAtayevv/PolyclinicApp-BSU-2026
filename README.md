<div align="center">

# 🏥 PolyclinicApp (v2.0)

### Разработка мобильного приложения для медицинского учреждения

**Модернизированная распределенная медицинская информационная система под Android**  
*(замкнутый трехролевой цикл • атомарные транзакции `slot_locks` • ЭМК • Cloud Functions • дежурный ИИ-консультант)*

[![Kotlin](https://img.shields.io/badge/Kotlin-Coroutines%20%26%20Flow-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/develop/ui/compose)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%7C%20Auth%20%7C%20Functions%20%7C%20FCM-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![TypeScript](https://img.shields.io/badge/Cloud%20Functions-TypeScript%202nd%20Gen-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![OpenRouter API](https://img.shields.io/badge/AI%20Triage-OpenRouter%20API-0B6E75?style=for-the-badge)](https://openrouter.ai/)
[![Min SDK](https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://developer.android.com/)

---

**Белорусский государственный университет (БГУ)**  
Факультет прикладной математики и информатики (ФПМИ) • Кафедра технологий программирования  
**Курсовая работа (4 курс, 13 группа, специальность «Прикладная информатика»)**  
**Автор:** Атаев Перман Назар оглы &nbsp;|&nbsp; **Научный руководитель:** старший преподаватель Зенько Т. А. &nbsp;|&nbsp; **Минск, 2026**

</div>

---

## 📑 Содержание

1. [О проекте и цель модернизации](#-о-проекте-и-цель-модернизации)
2. [Сравнительный анализ аналогов](#-сравнительный-анализ-аналогов)
3. [Технологический стек и эволюция проекта](#-технологический-стек-и-эволюция-проекта)
4. [Архитектура приложения (MVVM + Clean Architecture)](#-архитектура-приложения-mvvm--clean-architecture)
5. [База данных Cloud Firestore, транзакции и безопасность](#-база-данных-cloud-firestore-транзакции-и-безопасность)
6. [Диаграммы поведения системы (UML)](#-диаграммы-поведения-системы-uml)
7. [Интерфейс пользователя и дизайн-система](#-интерфейс-пользователя-и-дизайн-система)
8. [Дежурный ИИ-консультант (OpenRouter API)](#-дежурный-ии-консультант-openrouter-api)
9. [Серверная автоматизация (Cloud Functions + FCM)](#-серверная-автоматизация-cloud-functions--fcm)
10. [Тестирование и оценка производительности](#-тестирование-и-оценка-производительности)
11. [Структура репозитория](#-структура-репозитория)
12. [Инструкция по сборке и запуску](#-инструкция-по-сборке-и-запуску)
13. [Перспективы развития (дипломный проект)](#-перспективы-развития-дипломный-проект)

---

## 🎯 О проекте и цель модернизации

**PolyclinicApp v2.0** — распределенная медицинская информационная система (МИС) для организации амбулаторного приема, динамического управления расписанием врачей и ведения электронных протоколов осмотра (ЭМК).

Проект стал результатом комплексного реинжиниринга прототипа 3-го курса (Java / XML / MVC) и устраняет его системные ограничения:

* **Защита от двойной записи (Double Booking):** вместо статического массива времени и прямой вставки `.add()` внедрен генератор расписания `ScheduleSlotGenerator` и атомарное бронирование `db.runTransaction` через коллекцию-семафор `slot_locks`.
* **Замкнутый трехролевой цикл + ЭМК:** к контурам «Пациент» и «Администратор» добавлен изолированный **«Кабинет врача»** с оформлением электронного протокола осмотра (`medicalReport` с диагнозом МКБ-10), мгновенно отображаемого в архиве пациента.
* **Нормализованная модель данных и RBAC:** даты переведены из строк в `Timestamp (UTC)`, настроены серверные правила `firestore.rules` на основе JWT Custom Claims (`role`, `doctorId`).
* **Серверная автоматизация:** ручная отправка уведомлений заменена событийными триггерами и планировщиком напоминаний **Cloud Functions (TypeScript, 2nd Gen)**.
* **Интеллектуальная маршрутизация:** интегрирован модуль **дежурного ИИ-консультанта** на базе **OpenRouter API** для первичного триажа симптомов с переходом к профильному врачу в одно касание.

---

## 📊 Сравнительный анализ аналогов

Перед проектированием выполнен сравнительный анализ четырех показательных систем, используемых в Республике Беларусь, СНГ и Европе:

| Критерий сравнения | Talon.by (РБ) | 103.by (РБ) | ЕМИАС.ИНФО (СНГ) | Doctolib (Европа) | **PolyclinicApp (v2.0)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Замкнутый трехролевой контур (Пациент / Врач / Админ)** | Частично (веб) | Нет | Да | Да | **Да (единое приложение)** |
| **Динамический конструктор расписания и смен** | Через внеш. МИС | Нет | Да | Да | **Да (`schedules` + `runBatch`)** |
| **Транзакционная защита от двойной записи** | Да (на серв. МИС) | Зависит от клиники | Да | Да | **Да (`runTransaction` + `slot_locks`)** |
| **Встроенная ЭМК и протоколы осмотра** | Нет | Нет | Да | Частично | **Да (`medicalReport` в ЭМК)** |
| **Дежурный ИИ-триаж симптомов и маршрутизация** | Нет | Нет | Нет | Нет | **Да (OpenRouter API)** |
| **Автоматические Push-уведомления и напоминания** | Частично (SMS/e-mail) | Частично | Да | Да | **Да (Cloud Functions + FCM)** |
| **Адаптивный интерфейс (смартфон и планшет)** | Веб-адаптация | Смартфон | Да | Да | **Да (Material 3, `WindowSizeClass`)** |
| **Возможность автономного внедрения в клинику** | Ограничена | Нет (агрегатор) | Нет (закрытая гос. МИС) | Платный SaaS | **Да (облачный BaaS Firebase)** |

---

## 🛠 Технологический стек и эволюция проекта

| Критерий | Версия 3-го курса | Модернизированная версия (4-й курс) |
| :--- | :--- | :--- |
| **Язык программирования** | Java (JDK) | **Kotlin** (Null Safety, Coroutines, `StateFlow`, `callbackFlow`) |
| **UI-фреймворк и дизайн** | XML Layouts, `RecyclerView` | **Jetpack Compose**, **Material Design 3** («Clinical Teal & Nordic Porcelain») |
| **Архитектура клиента** | MVC (логика внутри `Activity`) | **Single-Activity**, **MVVM + Clean Architecture** (UDF + DIP) |
| **Ролевая модель** | 2 роли (Пациент, Админ) | **3 роли** (Пациент, Врач, Администратор) + JWT Custom Claims |
| **Управление расписанием** | Статический массив + `.add()` | Динамический генератор + транзакции `slot_locks` |
| **Серверная логика** | Ручная отправка FCM из консоли | **Cloud Functions 2nd Gen (TypeScript)** + составной индекс Firestore |
| **Интеллектуальный модуль** | Отсутствует | **Дежурный ИИ-консультант** (`OpenRouter API`, `AiResponseParser`) |
| **Тестирование** | Ручное тестирование | Пирамида тестов: **JUnit 4 (14/14)**, **Compose UI Test (4/4)**, **E2E (10/10)** |

---

## 🏗 Архитектура приложения (MVVM + Clean Architecture)

Клиентская часть построена по принципу **Single-Activity Architecture** (`MainActivity` → `RoleBasedAppHost` → `AdaptiveAppScaffold`) с жестким соблюдением правила зависимостей Clean Architecture (DIP): центральный слой `domain` написан на чистом Kotlin без зависимостей от Android SDK и Firebase, что обеспечивает быстрое модульное тестирование на JVM.

<p align="center">
  <img src="docs/images/architecture_mvvm.png" alt="Архитектурная диаграмма MVVM + Clean Architecture" width="100%" />
</p>

* **Presentation Layer (`ui/`, `core/navigation/`):** stateless-экраны Jetpack Compose, адаптивная навигация (`NavigationBar` при ширине `< 600 dp` и `NavigationRail` при `≥ 600 dp`), `ViewModel` с реактивным потоком `StateFlow<UiState>`.
* **Domain Layer (`domain/`):** модели предметной области (`UserProfile`, `Doctor`, `DoctorSchedule`, `Appointment`, `MedicalReport`), генератор слотов `ScheduleSlotGenerator`, конечный автомат `AppointmentStateMachine`, парсер `AiResponseParser` и 4 интерфейса репозиториев (`AuthRepository`, `DoctorRepository`, `AppointmentRepository`, `AiConsultantRepository`).
* **Data & Core Layer (`data/repository/`, `core/`):** реализации репозиториев поверх Firebase SDK и OpenRouter API; real-time слушатели `addSnapshotListener` обернуты в `callbackFlow` с корректным освобождением ресурсов в `awaitClose`.

---

## 🗄 База данных Cloud Firestore, транзакции и безопасность

Спроектирована нормализованная документоориентированная схема из **пяти корневых коллекций** (`users`, `doctors`, `schedules`, `appointments`, `slot_locks`) и вложенного объекта электронного протокола осмотра `medicalReport`:

<p align="center">
  <img src="docs/images/firestore_er.png" alt="ER-диаграмма Cloud Firestore" width="100%" />
</p>

### Механизм защиты от двойной записи (`slot_locks`)

Поскольку клиентский SDK Cloud Firestore внутри `db.runTransaction` поддерживает проверки только по точным ссылкам на документы (`DocumentReference`), для каждого временного окна формируется детерминированный ключ:

```text
slotId = doctorId + "_" + yyyyMMdd + "_" + HHmm   // например: doc_ivanov_20261120_0930
```

Внутри неделимой транзакции `bookAppointmentTransactional`:
1. Читается документ `slot_locks/{slotId}`.
2. Если документ существует и `status == "active"`, транзакция прерывается исключением `SlotAlreadyTakenException` (сериализуемость Firestore гарантирует отказ второму конкурентному запросу).
3. Если слот свободен или ранее отменен (`status == "cancelled"`), атомарно записываются `slot_locks/{slotId}` (`status = "active"`) и новый документ талона в `appointments`.

### Конечный автомат статусов талона (`AppointmentStateMachine`)

| Текущий статус | Действие | Целевой статус | Инициатор | Побочный эффект |
| :--- | :--- | :---: | :---: | :--- |
| *Начальное* | Транзакционное бронирование | `active` | Пациент / Админ | Блокировка `slot_locks/{slotId}` |
| `active` | Подтверждение регистратурой | `confirmed` | Администратор | Push-уведомление пациенту (FCM) |
| `active` / `confirmed` | Завершение приема с протоколом | `completed` | Врач | Сохранение `medicalReport` в ЭМК |
| `active` / `confirmed` | Отмена записи пациентом | `cancelled` | Пациент | Освобождение `slot_locks` (`cancelled`) |
| `active` / `confirmed` | Отмена записи клиникой | `cancelled` | Врач / Админ | Освобождение `slot_locks` + Push с причиной |

### Разграничение доступа (RBAC) и структура в консоли Firebase

Декларативные правила [`firestore.rules`](firestore.rules) проверяют аутентификацию и JWT Custom Claims (`request.auth.token.role`, `request.auth.token.doctorId`) на сервере: пользователь не может изменить собственную роль, прочитать чужую ЭМК или перезаписать занятый слот.

<p align="center">
  <img src="docs/images/firebase_firestore_console.png" alt="Структура коллекций в консоли Cloud Firestore" width="95%" />
</p>

---

## 📐 Диаграммы поведения системы (UML)

<details open>
<summary><b>Диаграмма вариантов использования (Use Case) и диаграмма последовательности транзакционного бронирования (Sequence)</b></summary>

<br/>

<p align="center">
  <img src="docs/images/use_case_diagram.png" alt="Диаграмма вариантов использования (Use Case)" width="68%" />
  <br/>
  <sub><i>Рисунок 2.3 — Диаграмма вариантов использования трехролевой МИС «PolyclinicApp v2.0»</i></sub>
</p>

<br/>

<p align="center">
  <img src="docs/images/sequence_booking.png" alt="Диаграмма последовательности транзакционного бронирования" width="98%" />
  <br/>
  <sub><i>Рисунок 2.4 — Диаграмма последовательности конкурентного транзакционного бронирования</i></sub>
</p>

</details>

---

## 📱 Интерфейс пользователя и дизайн-система

Реализована адаптивная дизайн-система **«Clinical Teal & Nordic Porcelain»** на базе Material Design 3 с поддержкой светлой (`#F5F8F9` / `#0B6E75`) и темной (`#0E1618` / `#72D6DD`) тем, шрифтовой пары **Manrope + Inter**, полноэкранного режима **Edge-to-Edge** и сдержанных state-driven микроанимаций (`animateColorAsState`, `AnimatedVisibility`, `rememberInfiniteTransition`).

### 1. Аутентификация и контур «Пациент»

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/ui_auth.png" width="210" alt="Вход и регистрация" /><br/>
      <sub><b>Вход и регистрация</b><br/><code>AuthScreen</code></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/ui_patient_catalog.png" width="210" alt="Каталог врачей" /><br/>
      <sub><b>Каталог и фильтры</b><br/><code>DoctorsCatalogScreen</code></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/ui_patient_booking.png" width="210" alt="Запись на прием" /><br/>
      <sub><b>Запись (слот 10:00 занят)</b><br/><code>BookingScreen</code></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/ui_patient_tickets.png" width="210" alt="Предстоящие талоны" /><br/>
      <sub><b>Активный талон</b><br/><code>MyAppointmentsScreen</code></sub>
    </td>
  </tr>
</table>

### 2. Замкнутый цикл: «Администратор» → «Врач» → «ЭМК пациента»

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/images/ui_admin_doctors.png" width="210" alt="Регистратор: врачи" /><br/>
      <sub><b>CRUD врачей и графиков</b><br/><code>AdminDoctorsTab</code></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/ui_admin_appointments.png" width="210" alt="Регистратор: журнал записей" /><br/>
      <sub><b>Подтверждение заявки</b><br/><code>AdminAppointmentsTab</code></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/ui_doctor_dashboard.png" width="210" alt="Кабинет врача" /><br/>
      <sub><b>Очередь врача</b><br/><code>DoctorDashboardScreen</code></sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/images/ui_doctor_protocol.png" width="210" alt="Протокол осмотра" /><br/>
      <sub><b>Протокол осмотра (K04.0)</b><br/><code>MedicalReportDialog</code></sub>
    </td>
  </tr>
</table>

### 3. Архив ЭМК и шторка профиля (`ModalBottomSheet`)

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/ui_patient_emr.png" width="220" alt="Архив и ЭМК пациента" /><br/>
      <sub><b>Готовый протокол в ЭМК пациента</b><br/>Вкладка «Архив и ЭМК»</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/ui_profile_patient.png" width="220" alt="Профиль пациента" /><br/>
      <sub><b>Шторка профиля (Пациент)</b><br/><code>ProfileBottomSheet</code></sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/ui_profile_doctor.png" width="220" alt="Профиль врача" /><br/>
      <sub><b>Шторка профиля (Врач)</b><br/>Отображение роли и редактирование</sub>
    </td>
  </tr>
</table>

---

## 🤖 Дежурный ИИ-консультант (OpenRouter API)

Модуль первичной маршрутизации (`AiConsultantScreen`, `AiConsultantViewModel`, `AiResponseParser`, `VertexAiConsultantRepository`) интегрирован со шлюзом **OpenRouter API** (`openrouter/free`) поверх HTTPS без необходимости VPN-туннелирования.

<table>
  <tr>
    <td width="34%" align="center">
      <img src="docs/images/ui_ai_consultant.png" width="235" alt="Чат с ИИ-консультантом" /><br/>
      <sub><i>Диалог по жалобе «Зубная боль» с переходом к стоматологу</i></sub>
    </td>
    <td width="66%" valign="top">
      <ul>
        <li><b>Постоянный медицинский дисклеймер:</b> закреплен в верхней панели экрана (рекомендации носят справочный характер и не заменяют очный осмотр).</li>
        <li><b>Парсер служебных тегов (<code>AiResponseParser</code>):</b> регулярные выражения извлекают из ответа модели теги <code>[[SPECIALTY:...]]</code> и <code>[[URGENT]]</code>, очищают текст и регистронезависимо сопоставляют специальность с актуальным каталогом клиники.</li>
        <li><b>Переход к записи в 1 касание:</b> при совпадении профиля отображается интерактивный <code>AssistChip</code> («Подобрать время: Стоматолог →»), который фильтрует каталог врачей и переводит пациента на вкладку «Врачи».</li>
        <li><b>Детектор неотложных состояний:</b> маркер <code>[[URGENT]]</code> выводит предупреждение о вызове скорой помощи (<b>103</b>).</li>
        <li><b>Защита API-ключа:</b> ключ хранится локально в <code>local.properties</code> и пробрасывается через <code>BuildConfig</code>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## ☁️ Серверная автоматизация (Cloud Functions + FCM)

Серверный модуль [`functions/src/index.ts`](functions/src/index.ts) разработан на **TypeScript** для среды **Cloud Functions for Firebase (2nd Gen, регион `europe-west1`)** и включает 4 облачные функции:

1. `onAppointmentCreated` (`onDocumentCreated`) — отправляет Push-подтверждение пациенту и уведомление врачу о новой записи.
2. `onAppointmentStatusChanged` (`onDocumentUpdated`) — рассылает уведомления при переходах `confirmed`, `completed` (готовность протокола ЭМК) и `cancelled` (с причиной отмены и оповещением врача об освобождении слота).
3. `sendAppointmentReminders` (`onSchedule`, каждые 15 минут) — ищет предстоящие визиты в ближайшие 2 часа (`reminder2hSent == false`), отправляет напоминания и пакетно (`db.batch()`) выставляет флаг отправки.
4. `syncUserRoleClaims` (`onDocumentWritten` по `users/{userId}`) — синхронизирует `role` и `doctorId` в JWT Custom Claims.

Для выполнения составного запроса планировщика развернут составной индекс Cloud Firestore (`reminder2hSent ↑`, `status ↑`, `appointmentDateTime ↑`), а серверный модуль скомпилирован `tsc` без ошибок:

<table>
  <tr>
    <td align="center" width="54%">
      <img src="docs/images/firebase_composite_index.png" width="100%" alt="Составной индекс Firestore" /><br/>
      <sub><b>Составной индекс коллекции <code>appointments</code> в Cloud Firestore</b></sub>
    </td>
    <td align="center" width="46%">
      <img src="docs/images/cloud_functions_build.png" width="100%" alt="Компиляция TypeScript" /><br/>
      <sub><b>Сборка серверного модуля (<code>npm run build → tsc</code>)</b></sub>
    </td>
  </tr>
</table>

---

## 🧪 Тестирование и оценка производительности

Реализована трехуровневая пирамида верификации:
* **Модульное тестирование (JUnit 4):** 14/14 тестов пройдено за `12 с 959 мс` (`ScheduleSlotGeneratorTest` — 4, `AppointmentStateMachineTest` — 5, `AiResponseParserTest` — 4 + базовый тест).
* **Инструментальное Compose UI-тестирование (`AuthScreenTest`):** 4/4 теста пройдено на физическом смартфоне **HUAWEI LMR-LX9** за `8 с` чистого времени.
* **Сквозное E2E-тестирование и верификация RBAC:** 10/10 тестовых сценариев (`TC-01`–`TC-10`), включая конкурентную блокировку `slot_locks`, ИИ-маршрутизацию, полный жизненный цикл талона и отказ `PERMISSION_DENIED` в `firestore.rules`.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/test_unit_results.png" width="100%" alt="Результаты Unit-тестов" /><br/>
      <sub><b>Unit-тесты доменного слоя: 14 / 14 passed</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/test_compose_ui_results.png" width="100%" alt="Результаты Compose UI-тестов" /><br/>
      <sub><b>Compose UI-тесты (HUAWEI LMR-LX9): 4 / 4 passed</b></sub>
    </td>
  </tr>
</table>

### Сравнительные замеры ресурсоемкости

| Показатель | Версия 3-го курса (Java + XML) | Версия 4-го курса (Kotlin + Compose) |
| :--- | :---: | :---: |
| **Среднее потребление RAM** | 75–85 МБ | **95–115 МБ** (< 3% ОЗУ, без утечек) |
| **Размер установочного пакета (APK)** | ~28 МБ | **24–26 МБ** (оптимизация R8) |
| **Сетевой трафик за базовый сеанс** | 100–150 КБ | **100–160 КБ** (+ 3–6 КБ на запрос ИИ) |
| **Задержка синхронизации между ролями** | < 1 с | **< 1 с** (включая транзакцию `slot_locks`) |
| **Расход заряда батареи (30 мин работы)** | 1,5–2% | **1,5–2%** |

---

## 📂 Структура репозитория

```text
PolyclinicApp/
├── app/
│   ├── src/
│   │   ├── main/java/com/perman/polyclinicapp/
│   │   │   ├── MainActivity.kt               # Single-Activity, Edge-to-Edge, ролевая маршрутизация
│   │   │   ├── core/
│   │   │   │   ├── common/                   # SlotAlreadyTakenException, InvalidStatusTransitionException
│   │   │   │   ├── navigation/               # AdaptiveAppScaffold, NavDestinationItem
│   │   │   │   └── notifications/            # MyFirebaseMessagingService, каналы FCM
│   │   │   ├── domain/
│   │   │   │   ├── model/                    # UserProfile, UserRole, Doctor, Appointment, MedicalReport
│   │   │   │   ├── repository/               # Интерфейсы репозиториев (DIP)
│   │   │   │   ├── usecase/                  # ScheduleSlotGenerator, AppointmentStateMachine
│   │   │   │   └── util/                     # AiResponseParser
│   │   │   ├── data/
│   │   │   │   └── repository/               # Firebase*Repository, VertexAiConsultantRepository (OpenRouter)
│   │   │   └── ui/
│   │   │       ├── theme/                    # Color.kt, Type.kt, Theme.kt (Clinical Teal & Nordic Porcelain)
│   │   │       ├── components/               # PolyclinicComponents.kt, ProfileBottomSheet
│   │   │       └── screens/                  # auth/, patient/, doctor/, admin/
│   │   ├── test/java/com/perman/polyclinicapp/         # Unit-тесты (JUnit 4)
│   │   └── androidTest/java/com/perman/polyclinicapp/  # Compose UI-тесты (AuthScreenTest)
│   └── build.gradle.kts
├── functions/
│   ├── src/index.ts                          # Cloud Functions 2nd Gen (TypeScript)
│   └── package.json
├── docs/images/                              # Диаграммы (MVVM, ER, UML) и скриншоты интерфейса
├── firestore.rules                           # Серверные правила безопасности Cloud Firestore (RBAC)
├── firebase.json                             # Конфигурация Firebase CLI
└── settings.gradle.kts
```

---

## 🚀 Инструкция по сборке и запуску

### Системные требования
* **Android Studio** (Ladybug / Meerkat или выше), **JDK 17+**, **Android SDK 34/35**
* Устройство или эмулятор с **Android 8.0+ (API 26+)** и установленными **Google Play Services**
* **Node.js 18+** (для компиляции серверного модуля `functions`)

### Шаги запуска
1. **Клонируйте репозиторий** и откройте папку `PolyclinicApp` в Android Studio:
   ```bash
   git clone https://github.com/<your-username>/PolyclinicApp.git
   ```
2. **Подключите Firebase:** поместите файл `google-services.json` вашего проекта Firebase (с включенными Auth Email/Password, Cloud Firestore и FCM) в каталог `app/`.
3. **Укажите API-ключ ИИ-консультанта:** добавьте в локальный файл `local.properties` (в корне проекта):
   ```properties
   OPENROUTER_API_KEY=your_openrouter_api_key_here
   ```
4. **Соберите и запустите Android-приложение** из Android Studio или через Gradle:
   ```bash
   ./gradlew assembleDebug
   ```
5. **Запустите автоматизированные тесты:**
   ```bash
   ./gradlew testDebugUnitTest            # 14 модульных Unit-тестов (JVM)
   ./gradlew connectedDebugAndroidTest    # 4 инструментальных Compose UI-теста (устройство)
   ```
6. **Сборка серверных функций Cloud Functions (TypeScript):**
   ```bash
   cd functions
   npm install
   npm run build
   ```

---

## 🗺 Перспективы развития (дипломный проект)

1. **Кроссплатформенная экосистема (Web-АРМ + Mobile):** десктопный веб-интерфейс (React + TypeScript) для врачей и регистратуры с модулем управленческой аналитики поверх общей БД Firestore.
2. **Интеллектуально-алгоритмическое ядро:** ML-прогнозирование риска неявки пациента (*No-Show Prediction*), умный лист ожидания и расширение ИИ-консультанта до архитектуры **RAG** по базе знаний клиники.
3. **Цифровизация документооборота и QR-терминал:** генерация QR-кодов электронных талонов для чек-ина в терминале регистратуры и экспорт медицинских заключений/рецептов в PDF.
4. **Нагрузочное тестирование:** симуляция сотен конкурентных запросов к `slot_locks`, профилирование задержек и оптимизация составных индексов Cloud Firestore.
