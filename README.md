<p align="center">
    <a href="https://lb8.ru" title="WEB-[ло]мастерская - Сайт"><img src="https://raw.githubusercontent.com/muba4/mb4vhost/bbe93d10d232d08b4bcec017a487bde774beadbc/docs/images/logo-egg-ru.svg" width="400" height="197" alt="WEB-[ло]мастерская - Логотип"></a>
</p>

# mb4vhost

Bash tooling that creates and removes a virtual host on a VDS together with
all the services around it.

**Status: in development. There is no runnable code yet — do not install it.**

## Overview in English

`mb4vhost` is meant for developers who build applications with AI assistants
and do not want to learn server administration. You give it a domain name;
it prepares the infrastructure around it:

- system user and group, directory tree;
- nginx virtual host and PHP-FPM pool;
- Let's Encrypt certificate and log rotation;
- MariaDB database and user;
- FTP/FTPS access;
- DKIM mail signing;
- workers and scheduler for Laravel.

Configurations are provided for static sites (HTML+CSS+JS), Joomla, WordPress
and Laravel. The list is extensible.

Scope boundary: infrastructure only. Your application code and its `.env` file are out of scope.

Target environment: a fresh VDS. Installing on an already configured server is at your own risk: matching its templates and naming rules is not guaranteed.

The interface and the full documentation are in Russian. This English section
is a short overview.

**Want it in your language?** If the project looks useful to you and you would
like the interface and documentation translated, please tell the developer via
the project page: https://lb8.ru/projects/23

License: MIT. A request from the author — please keep the link to the hosting
provider we use and recommend: https://firstvds.ru/?from=17960
It is a request, not a license condition. Full text with Russian translation: [docs/license.md](https://github.com/muba4/mb4vhost/blob/main/docs/license.md).

---

## Описание на русском

`mb4vhost` — набор bash-скриптов для создания и удаления виртуального хоста
на VDS со всеми нужными службами.

🔴 **Состояние: в разработке. Рабочего кода нет — устанавливать пока нечего.**

### Для кого

Для тех, кто пишет приложения с ИИ-ассистентами и не хочет осваивать
администрирование сервера.

### Что будет делать

- пользователь и группа, дерево каталогов;
- виртуальный хост nginx и пул PHP-FPM;
- сертификат Let's Encrypt и ротация логов;
- база и пользователь MariaDB;
- доступ FTP/FTPS;
- почтовая подпись DKIM;
- воркеры и планировщик для Laravel.

Конфигурации — для статики (HTML+CSS+JS), Joomla, WordPress и Laravel.
Перечень расширяемый.

### Чего не делает

Только инфраструктура. Код вашего приложения и его `.env` — вне охвата.
Смена продукта на хосте выполняется пересозданием: резервная копия,
полное удаление, создание заново. Переезд между хостами не проектируется.

### Где разрабатывается и проверяется

Debian 12. Поддержка других дистрибутивов не заявлена.

## Целевая среда и ответственность

Продукт рассчитан на новый VDS: он поднимает всё нужное для работы сайтов, а его шаблоны и правила именования изначально рабочие. При создании виртуального хоста средствами продукта права заданы, и каждому хосту соответствует свой системный пользователь и группа.

Установка на уже настроенный сервер допускается и выполняется на риск пользователя. Совпадение такой среды с шаблонами и правилами продукта не гарантируется: ответственность за расхождения несёт тот, кто устанавливает продукт, а не его разработчики.

Расхождения при этом не скрываются. Продукт показывает их и разъясняет, что потребуется изменить; пути к каталогам сайта и унаследованные имена он принудительно не меняет — их смена затрагивает код и настройки вашего приложения.

Этот раздел описывает область, в которой продукт проверяется, и не ограничивает прав, предоставленных лицензией MIT.

### Разделы документации

| Раздел | Состояние |
| --- | --- |
| Установка: архивом и через git | ⚠️ будет написан после появления точки входа |
| Инициализация и первый запуск | ⚠️ в разработке |
| Меню и навигация | ⚠️ в разработке |
| Создание виртуального хоста | ⚠️ в разработке |
| Удаление виртуального хоста | ⚠️ в разработке |
| Настройки `.env` | ⚠️ в разработке |
| Безопасность и резервные копии | ⚠️ в разработке |
| Частые вопросы | ⚠️ в разработке |

### Настройки

Шаблон настроек — `.env.example`. Рабочий файл `.env` создаётся копированием
шаблона и не публикуется: он исключён в `.gitignore`.

### Просьба автора

Если вы копируете или распространяете этот продукт, пожалуйста, сохраните
ссылку на хостинг, которым мы пользуемся и который рекомендуем:
https://firstvds.ru/?from=17960

Это просьба, а не условие лицензии.

### Лицензия

MIT. Канонический текст — в файле [LICENSE](https://github.com/muba4/mb4vhost/tree/main?tab=MIT-1-ov-file). Полный текст с русским переводом и просьбой автора — в [docs/license.md](https://github.com/muba4/mb4vhost/blob/main/docs/license.md).

### Ссылки

- Страница проекта: https://lb8.ru/projects/23
- Пожелания о переводе на другие языки — туда же.
