# PON Monitor (Ponmon) - Головна сторінка Wiki

<p align="center">
  <a href="https://stand-with-ukraine.pp.ua"><img src="https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg" alt="#StandWithUkraine" /></a>
</p>

[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://vshymanskyy.github.io/StandWithUkraine/)

## Огляд модуля

**PON Monitor (Ponmon)** - це комплексний модуль для моніторингу PON (Passive Optical Network) обладнання, розроблений для білінгової системи [NoDeny Next](https://nodeny.com.ua/).

### Функціонал

- ✅ **Пошук ONU за OLT** та занесення до БД білінгу
- ✅ **Моніторинг стану та загасання ONU** з відстеженням RX/TX потужності  
- ✅ **Графіки загасання ONU** з історичними даними
- ✅ **Отримання FDB таблиці OLT** та зіставлення з ONU
- ✅ **Відображення в картці абонента** за якою ONU він знаходиться (динамічно)
- ✅ **Пошук ONU** за серійним номером (GPON) або MAC (EPON)
- ✅ **Фільтр ONU по PON дереву**
- ✅ **Можливість додавання власних функцій для виконання з ONU**
- ✅ **Прив'язка ONU до абонента/точки топології**
- ✅ **Можливість винести на окрему базу даних**

---

## Документація

### Початок роботи
- **[Встановлення та налаштування](1-Installation-and-Configuration)** - детальна інструкція по встановленню

### Технічна документація
- **[AJAX та веб-інтерфейс](2-AJAX-and-Web-Interface)** - документація по інтерфейсах
- **[Архітектура модуля](3-Architecture-and-Components)** - опис компонентів та їх взаємодії
- **[Структура бази даних](4-Database-Schema)** - детальний опис таблиць БД

### Розширення функціональності
- **[Підтримувані вендори та моделі](5-Supported-Vendors-and-Models)** - детальний список обладнання
- **[Розробка модулів вендорів](6-Development-Guide)** - інструкція для розробників
- **[Розробка кастомних меню](https://github.com/Mr-Method/Ponmon_Menu)** - репозиторій з прикладами

## Термінологія

| Термін | Опис |
|--------|------|
| **OLT** (Optical Line Terminal) | Оптичний термінал, який забезпечує з'єднання через оптичне волокно до ONU |
| **ONU** (Optical Network Unit) | Оптичний мережевий пристрій на стороні абонента |
| **FDB** (Forwarding Database) | База даних MAC-адрес за ONU |
| **RX** (Receive) | Потужність прийнятого сигналу (dBm) |
| **TX** (Transmit) | Потужність переданого сигналу (dBm) |
| **GPON** | Gigabit Passive Optical Network |
| **EPON** | Ethernet Passive Optical Network |

## Системні вимоги

### Perl модулі
- `Parallel::ForkManager >= 2.02`
- `Net::Telnet::Cisco >= 1.12`
- `Net::SNMP >= 6.0.1`
- `Net::SNMP::Util >= 1.04`

### Підтримка обладнання

Підтримується тільки те обладнання, яке було в наявності розробника або доступне для тестування. Функціонал та підтримка нового обладнання розширюватиметься поступово.

### Зв'язок з розробником

- **Форум**: [forum.nodeny.com.ua](https://forum.nodeny.com.ua/index.php?action=profile;u=1139)
- **Telegram**: [@MrMethod](https://t.me/MrMethod)
- **GitHub**: [Mr-Method/Ponmon](https://github.com/Mr-Method/Ponmon)

---

