# Архітектура та компоненти PON Monitor

## Огляд архітектури

PON Monitor побудований за модульним принципом і складається з трьох основних рівнів:

```mermaid
graph TB
    subgraph "Web Layer"
        WI[Web Interface]
        API[AJAX API]
        DB[(MySQL Database)]
    end
    
    subgraph "Init Layer"
        NOPON[_noponmon.pl]
        NOKRL[nokernel.pl]
    end

    subgraph "Core Layer"
        KERNEL[Kernel ponmon.pm]
        CLEAN[Cleanup ponmon_clean.pm]
    end
    
    subgraph "Vendor Layer"
        VENDORS[VENDORS]
        ZTE[ZTE Module]
        BDCOM[BDCOM Module] 
        STELS[STELS Module]
        VSOL[V-Solutions Module]
    end

    subgraph "Stack Layer"
        SNMP[SNMP Tools]
        TNC[Telnet]
    end

    subgraph "Hardware Layer"
        OLT1[OLT Device 1]
        OLT2[OLT Device 2]
        OLT3[OLT Device 3]
        OLTN[OLT Device N]
    end
    
    WI --> API
    API --> DB
    API --> VENDORS
    NOPON --> KERNEL
    NOKRL --> KERNEL
    NOKRL --> CLEAN
    KERNEL --> VENDORS
    KERNEL --> DB
    CLEAN --> DB
    VENDORS --> ZTE
    VENDORS --> BDCOM
    VENDORS --> STELS
    VENDORS --> VSOL
    ZTE --> SNMP
    BDCOM --> SNMP
    STELS --> SNMP
    VSOL --> SNMP
    ZTE --> TNC
    BDCOM --> TNC
    STELS --> TNC
    VSOL --> TNC
    SNMP --> OLT1
    SNMP --> OLT2
    SNMP --> OLT3
    SNMP --> OLTN
    TNC --> OLT1
    TNC --> OLT2
    TNC --> OLT3
    TNC --> OLTN
```

## Основні компоненти

### 1. Ядро модуля (Kernel Layer)

#### `kernel/ponmon.pm`
**Модуль ядра** - основний елемент системи моніторингу.

**Функції:**
- Створення потоків моніторингу для кожної OLT
- Збирання результатів повернутих від OLT  
- Зіставлення та занесення змін до БД
- Зіставлення авторизацій абонентів з таблицею FDB
- Управління процесами моніторингу

*Розташування: `./kernel/ponmon.pm`*

#### `kernel/ponmon_clean.pm`
**Модуль очищення** - відповідає за видалення застарілих даних.

**Функції:**
- Очищення кешу FDB
- Очищення старих прив'язок ONU
- Очищення старих графіків

### 2. SNMP інструменти

#### `nod/snmptools.pm`  
**Модуль SNMP** - модуль роботи з протоколом SNMP.

**Функції:**
- На вхід отримує HASH параметрів OLT
- На вхід отримує HASH OID'ів  
- На вхід отримує ім'я команди (walk/get/set)
- На виході віддає отриманий результат


### 3. Модулі вендорів

Кожен вендор має свій окремий модуль, який реалізує специфічну логіку роботи з обладнанням.

#### Логіка модуля вендора

Збірник OID'ів та функцій по роботі з даним вендором. При отриманні завдання від модуля ядра, залежно від **кроку**, виконує функції отримання та конвертування даних у єдину структуру та повертає hash із готовими даними модулю ядра.

Для отримання даних з SNMP використовує модуль `./nod/snmptools.pm`

### 4. Веб-інтерфейс

#### `web/ponmon.pl`
**Центральна сторінка модуля PON** - основна сторінка управління PON моніторингом.

**URL:** `stat.pl?a=ponmon`

**Функції:**
- Відображення списку ONU без сортування за OLT
- Пошук ONU за серійним номером (GPON) або MAC (EPON)
- Вхід на сторінку бінда ONU+OLT з інформацією про ONU
- Графіки та функції з ONU
- Статистика по статусах

#### Управління OLT

**URL:** `stat.pl?a=op&op=list&act=olt_list` - сторінка управління OLT

**Картка абонента:**
На сторінці картки абонента під основним блоком відображається блок PON, якщо абонент знаходиться за ONU.

#### AJAX модулі
- `web/ajOnuInfo.pl` - інформація про ONU
- `web/ajOnuGraph.pl` - графіки сигналу
- `web/ajOnuFdb.pl` - FDB таблиці
- `web/ajOnuMenu.pl` - меню дій з ONU
- `web/ajOnuPlace.pl` - прив'язка ONU до абонента
- `web/ajUserOnu.pl` - ONU в картці абонента

### 5. База даних

Модуль використовує спеціалізовані таблиці для зберігання даних PON мережі.

#### Основні таблиці:
- `pon_olt` - конфігурація OLT серверів
- `pon_onu` - інформація про ONU пристрої та привязка до абонента або ТКД
- `pon_bind` - прив'язки ONU до портів OLT
- `pon_fdb` - кеш FDB таблиць
- `pon_ports` - інформація про порти OLT (наразі не використовується)
- `pon_mon` - тимчасові дані моніторингу (не потрібна в версіях після 2025.09.01)
- `z{YYYY}_{MM}_{DD}_pon` - архівні дані по днях

## Потік даних

### 1. Цикл моніторингу

```mermaid
sequenceDiagram
    participant K as Kernel
    participant V as Vendor Module
    participant S as SNMP Tools
    participant O as OLT Device
    participant D as Database
    
    K->>V: Викликати модуль вендора
    V->>S: Створити SNMP сесію
    S->>O: SNMP запит (ONU список)
    O->>S: Відповідь з даними
    S->>V: Парсинг та конвертація
    V->>K: Структуровані дані
    K->>D: Збереження в БД
    
    Note over K,D: Повторення для кожної OLT
```

### 2. Обробка FDB

```mermaid
sequenceDiagram
    participant K as Kernel
    participant V as Vendor Module
    participant O as OLT Device
    participant D as Database
    participant B as Billing
    
    K->>V: Запит FDB таблиці
    V->>O: SNMP walk FDB
    O->>V: MAC адреси по портах
    V->>K: Структуровані дані
    K->>D: Збереження в pon_fdb
    K->>B: Зіставлення з абонентами
    K->>D: Оновлення зв'язків
```

### 3. Веб-запит

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web Interface
    participant A as AJAX Module
    participant D as Database
    
    U->>W: HTTP запит
    W->>A: Виклик AJAX
    A->>D: SQL запит
    D->>A: Дані
    A->>W: JSON відповідь
    W->>U: HTML сторінка
```

## Процеси та потоки

### 1. Основний процес моніторингу

```bash
perl nokernel.pl -m=ponmon -d &
```

**Робочий цикл:**
1. Читання конфігурації OLT з БД
2. Створення процесів для кожної активної OLT
3. Паралельна обробка через `Parallel::ForkManager`
4. Збереження результатів
5. Очікування до наступного циклу

### 2. Окремі процеси OLT

```bash
perl _noponmon.pl -o=1 -d &
```

**Переваги:**
- Незалежність роботи кожної OLT
- Відсутність блокування при недоступності одного пристрою
- Простіше налагодження проблем
- Можливість різних інтервалів моніторингу

### 3. Процес очищення
```bash
perl nokernel.pl -m=ponmon -d &
```

Запускається окремим процесом:
- Видалення старих записів FDB
- Очищення тимчасових даних
- Видалення старих графіків
- Оптимізація таблиць

