# Встановлення та налаштування PON Monitor

## Попередні вимоги

### Системні вимоги
- **ОС**: Linux (Debian/Ubuntu) або FreeBSD
- **Perl**: версія 5.16 або новіша
- **MySQL/MariaDB**: версія 5.7 або новіша
- **SNMP**: net-snmp пакет
- **NoDeny**: Next ревізія ?716 і вище

### Сумісність з NoDeny Next

> [!CAUTION]
> На момент написання документації модуль інтегрований в комплект поставки NoDeny Next (ревізія 715), і встановлювати стару версію не можна - вона не встановиться і може пошкодити існуючу БД.

> [!WARNING]  
> Для встановлення нової версії модуля потрібно використовувати майбутню ревізію NoDeny Next (інформація буде оновлена після виходу).

## Встановлення

### Крок 1: Завантаження модуля

#### Через Git (рекомендовано)
```bash
cd /usr/local/nodeny/modules/
git clone https://github.com/Mr-Method/Ponmon ./Ponmon
```

#### Завантаження конкретної версії
```bash
cd /usr/local/nodeny/modules/
# Для сумісності зі старими модулями вендорів
git clone -b v2025.08.20_old https://github.com/Mr-Method/Ponmon ./Ponmon
```

#### Ручне завантаження
Завантажте архів з [GitHub](https://github.com/Mr-Method/Ponmon/) та розпакуйте в `/usr/local/nodeny/modules/Ponmon`.

### Крок 2: Встановлення залежностей

#### Системні пакети

**Debian/Ubuntu:**
```bash
apt-get update
apt-get install libsnmp-dev libsnmp-perl
```

**FreeBSD:**
```bash
pkg install net-snmp p5-Net-SNMP p5-Net-SNMP-Util p5-Net-Telnet-Cisco p5-Net-Ping p5-Parallel-ForkManager
```

#### Perl модулі

**Через cpanm (рекомендовано):**
```bash
cd /usr/local/nodeny/modules/Ponmon/
cpanm --installdeps .
```

**Ручне встановлення:**
```bash
cpanm Parallel::ForkManager Net::Telnet::Cisco Net::SNMP Net::SNMP::Util
```

**Список необхідних модулів:**
- `Parallel::ForkManager >= 2.02`
- `Net::Telnet::Cisco >= 1.12`
- `Net::SNMP >= 6.0.1`
- `Net::SNMP::Util >= 1.04`

### Крок 3: Інсталяція модуля

```bash
cd /usr/local/nodeny/
perl install.pl -x
perl install.pl -w=www
```

### Крок 4: Оновлення структури БД

> [!WARNING]  
> Після встановлення нової версії модуля обов'язково потрібно оновити структуру БД.

**Що буде змінено:**
- Оновлення таблиці `pon_olt` для використання параметрів замість шаблонів
- Оновлення таблиці `pon_onu` для прив'язки до абонента або ТКД
- Оновлення таблиці `pon_bind` для запису дерева ONU
- Оновлення таблиці `pon_fdb`
- Конвертація параметрів з шаблонів

**Процедура оновлення:**

1. **Зупинити модуль ponmon:**
```bash
pkill -f "nokernel.pl -m=ponmon"
```

2. **Створити резервну копію (рекомендовано):**
```bash
mysqldump -u root -p nodeny pon_olt > pon_olt_backup.sql
```

3. **Запустити оновлення:**
```bash
perl /usr/local/nodeny/modules/Ponmon/bin/upgrade.pl
```

4. **Видалити старі тригери (для v2025.09.01+):**
```sql
USE nodeny;
DROP TRIGGER IF EXISTS `tr_aft_ins_pon`;
DROP TRIGGER IF EXISTS `tr_aft_upd_pon`;
```

## Налаштування

### Крок 1: Налаштування модуля в NoDeny

Увійдіть в адміністративну панель NoDeny та перейдіть:

**Налаштування → Модулі → PON-Monitor**

<img width="680" height="666" alt="image" src="https://github.com/Mr-Method/Ponmon/blob/assets/screenshots/tune_modules_ponmon.png?raw=true" />

### Крок 2: Налаштування ядра

**Налаштування → Ядро → Моніторинг PON**

<img width="724" height="686" alt="image" src="https://github.com/Mr-Method/Ponmon/blob/assets/screenshots/tune_kernel_ponmon.png?raw=true" />

### Крок 3: Додавання OLT серверів

> [!IMPORTANT]  
> Для додавання OLT серверів вам потрібно мати встановлені 'модулі вендорів' для ваших OLT.
>
> Придбати і завантажити їх можна в [особистому кабінеті NoDeny](https://app.nodeny-plus.com.ua/cgi-bin/stat.pl)

**Налаштування → OLT Сервера  → Додати OLT**

<img width="757" height="503" alt="image" src="https://github.com/Mr-Method/Ponmon/blob/assets/screenshots/o_pon_olt_new.png?raw=true" />

Для кожного OLT вкажіть:
- **Назва**: ідентифікатор OLT
- **IP адреса**: адреса обладнання
- **SNMP порт**: зазвичай 161
- **Вендор**: виберіть з списку
- **Модель**: модель обладнання
- **Параметри**: додаткові налаштування в текстовому форматі відповідно до вашого обладнання. Їх приклад є за посиланням "HELP"

<img width="1301" height="621" alt="image" src="https://github.com/Mr-Method/Ponmon/blob/assets/screenshots/o_pon_olt_help.png?raw=true" />

## Запуск та тестування

### Тестовий запуск

```bash
cd /usr/local/nodeny/
# Запуск з детальним логуванням
perl nokernel.pl -m=ponmon -vv
```

### Запуск в режимі демона

```bash
# Запуск в фоновому режимі
perl nokernel.pl -m=ponmon -d &
perl nokernel.pl -m=ponmon_clean -d &
```

### Автозапуск

 - Для Freebsd:
**Додати в /etc/rc.local:**
```bash
echo '/usr/bin/perl /usr/local/nodeny/nokernel.pl -m=ponmon -d &' >> /etc/rc.local
echo '/usr/bin/perl /usr/local/nodeny/nokernel.pl -m=ponmon_clean -d &' >> /etc/rc.local

```

 - Для Linux:
**Створити systemd сервіс:**
```ini
[Unit]
Description=NoDeny PON Monitor
After=network.target mysql.service

[Service]
Type=forking
User=root
WorkingDirectory=/usr/local/nodeny
ExecStart=/usr/bin/perl /usr/local/nodeny/nokernel.pl -m=ponmon -d
Restart=always

[Install]
WantedBy=multi-user.target
```

 - Або універсальний через supervisor (я обираю цей)

Встановимо supervisor
```bash
# Для Freebsd
pkg install -y py39-supervisor

service supervisor restart

# Для Linux-DEB
apt-get -y install supervisor

systemctl enable supervisor
service supervisor restart
```

Своримо конфігурацію запуску
```bash
# Для Freebsd
ee /usr/local/etc/supervisor/conf.d/ponmon.conf

# Для Linux
nano /etc/supervisor/conf.d/ponmon.conf
```

З наступним вмістом
```ini
[program:ponmon]
directory=/usr/local/nodeny/
command=/usr/bin/perl nokernel.pl -m=ponmon -d &
autostart=true
autorestart=true
stderr_logfile=/var/log/nodeny/ponmon.err.log
stdout_logfile=/var/log/nodeny/ponmon.out.log
```

перечитаємо налаштування і створимо каталог для логів
```bash
mkdir -p /var/log/nodeny
supervisorctl reread
supervisorctl update
```

Такі конфігурації потрібно створити і для `ponmon_clean` і, якщо використовуєте сканування кожної OLT в окремому процесі, для `noponmon`.

Переглянути перелік і стан керованих процесів можна через команду `supervisorctl status`

### Запуск окремих процесів для OLT

Для кращої продуктивності і індивідуальних інтервалів сканування рекомендується запускати кожну OLT в окремому процесі:

```bash
# Для OLT з ID=1
perl /usr/local/nodeny/_noponmon.pl -o=1 -vv

# Для OLT з ID=2  
perl /usr/local/nodeny/_noponmon.pl -o=2 -vv
```

## Веб-інтерфейс

Надайте адміністраторам права доступу:

<img width="383" height="164" alt="image" src="https://raw.githubusercontent.com/Mr-Method/Ponmon/refs/heads/assets/screenshots/admin_privilegies.png" />

Перейдіть по адресі для перегляду відсканованих ONU:
```
https://ваш-домен/cgi-bin/stat.pl?a=ponmon
```
