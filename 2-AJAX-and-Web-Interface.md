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

<img width="309" height="245" alt="image" src="https://github.com/user-attachments/assets/ef79dd7f-b004-4776-8ad5-2b792c8354ae" />

Відображається, якщо функція підтримується модулем вендору

### 2. ajOnuGraph.pl - Графіки сигналу

**Призначення:** Генерація графіків потужності сигналу для ONU.

<img width="1278" height="566" alt="image" src="https://github.com/user-attachments/assets/86bc10da-7485-4628-a490-9565d02c3434" />

### 3. ajOnuFdb.pl - FDB таблиця

**Призначення:** Отримання FDB записів для конкретної ONU.

<img width="1250" height="485" alt="image" src="https://github.com/user-attachments/assets/541a84ec-8589-4ffd-ac9a-602f7b27ea8c" />

### 4. ajOnuPlace.pl - Прив'язка ONU

**Призначення:** Управління прив'язками ONU до абонентів або ТКД.

<img width="262" height="204" alt="image" src="https://github.com/user-attachments/assets/55acd394-e337-47ff-a501-780e7f6332e8" />
<img width="300" height="145" alt="image" src="https://github.com/user-attachments/assets/5fa8561f-0ff4-4dac-95d7-072d1daed4f3" />

### 5. ajOnuMenu.pl - Меню дій з ONU

**Призначення:** Виконання команд управління ONU.

<img width="243" height="148" alt="image" src="https://github.com/user-attachments/assets/336b0b23-7678-4b1f-854a-ec49578da10c" />

Відображається за наявності хоч одного пункту, та з урахуванням прав доступу і в залежності від вендору

### 6. ajUserOnu.pl - ONU в картці абонента

**Призначення:** Відображення блоку PON в картці абонента.

<img width="979" height="149" alt="image" src="https://github.com/user-attachments/assets/20a8972b-4aeb-4386-be4d-2f6386eb54f7" />

