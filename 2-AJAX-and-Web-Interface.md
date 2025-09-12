# AJAX та веб-інтерфейс PON Monitor

## Веб-інтерфейс

### Головна сторінка - stat.pl?a=ponmon

Центральна сторінка модуля PON з основним функціоналом:

**URL:** `https://ваш-домен/cgi-bin/stat.pl?a=ponmon`

**Основні функції:**
- 📋 Відображення списку всіх ONU
- 🔍 Пошук ONU за серійним номером (GPON) або MAC (EPON)
- 📊 Статистика по статусах ONU
- ⚙️ Перехід до управління OLT
- 📈 Доступ до графіків та детальної інформації

### Управління OLT - stat.pl?a=op&op=list&act=olt_list

Сторінка конфігурації та управління OLT серверами:

**URL:** `https://ваш-домен/cgi-bin/stat.pl?a=op&op=list&act=olt_list`

**Функції:**
- ➕ Додавання нових OLT
- ✏️ Редагування налаштувань OLT
- 🗑️ Видалення OLT

### Картка абонента

В картці абонента під основним блоком відображається блок **PON**, якщо абонент знаходиться за ONU:

**Інформація:**
- 🔗 ONU до якої підключений абонент
- 📊 Поточні параметри сигналу (TX/RX)
- 📈 Посилання на сорінку ONU

## AJAX

Модуль використовує AJAX API для динамічного оновлення інтерфейсу без перезавантаження сторінки.

### 1. ajOnuInfo.pl - Інформація про ONU

**Призначення:** Отримання детальної інформації про конкретну ONU.

<img width="296" height="251" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/ajOnuInfo.png" />

Відображається, якщо функція підтримується модулем вендору

### 2. ajOnuGraph.pl - Графіки сигналу

**Призначення:** Генерація графіків потужності сигналу для ONU.

<img width="1285" height="417" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/ajOnuGraph.png" />

### 3. ajOnuFdb.pl - FDB таблиця

**Призначення:** Отримання FDB записів для конкретної ONU.

<img width="749" height="219" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/ajOnuFdb.png" />

### 4. ajOnuPlace.pl - Прив'язка ONU

**Призначення:** Управління прив'язками ONU до абонентів або ТКД.

<img width="279" height="277" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/ajOnuPlace.png" />

### 5. ajOnuMenu.pl - Меню дій з ONU

**Призначення:** Виконання команд управління ONU.

<img width="241" height="184" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/ajOnuMenu.png" />

Відображається за наявності хоч одного пункту, та з урахуванням прав доступу і в залежності від вендору

### 6. ajUserOnu.pl - ONU в картці абонента

**Призначення:** Відображення блоку PON в картці абонента.

<img width="960" height="131" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/ajUserOnu.png" />

