# OSINT: ссылки и программы

Подборка из 151 ссылки и программы для поиска по открытым источникам. Собрано 24.12.2026. Наглядная версия с поиском: файл `index.html`, скачайте его и откройте в браузере.

Для проверки своего цифрового следа, учёбы и законных расследований. «Проверьте вручную» значит, что сайт не ответил на автоматическую проверку. Сведения о ценах примерные. Программы не тестировались.

## С чего начать

- **Ник:** Sherlock → Maigret → WhatsMyName. Откройте каждое совпадение вручную.
- **Почта:** Have I Been Pwned → Epieos → GHunt. Смените пароли там, где была утечка.
- **Фото:** exif.tools → TinEye → Search by Image. Сверьте дату первой публикации.
- **Место на фото:** Search by Image → Overpass Turbo → Google Earth → SunCalc. Подтвердите минимум двумя деталями.
- **Telegram:** Lyzem → TGStat → Telesint. Сохраните копию поста.
- **Сайт или домен:** Web-Check → crt.sh → ViewDNS → Wayback Machine. Сравните с историей записей.
- **Компания:** Прозрачный бизнес → Rusprofile → Картотека арбитражных дел. Опирайтесь на официальный реестр.
- **Криптокошелёк:** Blockchair → Tonviewer → Breadcrumbs. Адрес сам по себе не доказывает владельца.
- **Подозрительный файл:** VirusTotal → Detect It Easy → ANY.RUN. Не запускайте его на своём компьютере.

## Ник и аккаунты

- [Sherlock](https://github.com/sherlock-project/sherlock): Поиск ника по сотням сайтов. Даёт ложные совпадения, проверяйте вручную. (бесплатно, обновлено 2026-12)
- [Maigret](https://github.com/soxoj/maigret): Похож на Sherlock, но проверяет больше сайтов и собирает отчёт с данными профилей. (бесплатно, обновлено 2026-12)
- [Snoop](https://github.com/snooppr/snoop): Поиск по нику с упором на русскоязычные сайты. (есть платное, обновлено 2026-12)
- [WhatsMyName](https://whatsmyname.app): Поиск ника прямо в браузере, без установки. (бесплатно · проверьте вручную)
- [NAMINT](https://seintpl.github.io/NAMINT): Из имени и фамилии строит варианты ников и готовые поисковые запросы. (бесплатно)
- [GitFive](https://github.com/mxrch/GitFive): Изучение профиля GitHub: история имён, связанные почты. (бесплатно, обновлено 2025-10)
- [ShareTrace](https://github.com/soxoj/sharetrace): Показывает, что ссылка «Поделиться» выдаёт о своём авторе. (бесплатно, обновлено 2026-12)
- [osint.rocks](https://osint.rocks): Несколько инструментов для ника и почты в одном окне браузера. (бесплатно · проверьте вручную)

## Почта

- [Have I Been Pwned](https://haveibeenpwned.com): Проверка, попадала ли ваша почта в известные утечки. Начните с неё. (бесплатно)
- [Epieos](https://epieos.com): По адресу почты показывает, на каких сервисах он зарегистрирован. (есть платное · проверьте вручную)
- [GHunt](https://github.com/mxrch/GHunt): Публичные данные аккаунта Google по адресу Gmail. Нужен вход в Google. (бесплатно, обновлено 2026-04)
- [mailcat](https://github.com/sharsil/mailcat): Ищет существующие почтовые адреса по нику. (бесплатно, обновлено 2026-09)
- [EmailRep](https://emailrep.io): Репутация адреса: возраст, признаки спама и мошенничества. (есть платное)
- [Hunter](https://hunter.io): Рабочие адреса компании по её домену. (есть платное)

## Фото и видео

- [TinEye](https://tineye.com): Обратный поиск картинки: где и когда она появлялась. (есть платное)
- [Search by Image](https://github.com/dessant/search-by-image): Расширение браузера: ищет картинку сразу в нескольких поисковиках. (бесплатно, обновлено 2026-06)
- [Lenso](https://lenso.ai): Обратный поиск изображений с помощью ИИ. (есть платное)
- [Lingolens](https://github.com/OSINT-mindset/lingolens): Google Lens с перебором языков: выдача зависит от языка. (бесплатно, обновлено 2026-05)
- [exif.tools](https://exif.tools): Метаданные файла онлайн: камера, дата, координаты. (бесплатно)
- [Jimpl](https://jimpl.com): Просмотр и удаление метаданных фото. (бесплатно)
- [FotoForensics](https://fotoforensics.com): Поиск следов редактирования снимка. (есть платное)
- [exifLooter](https://github.com/aydinnyunus/exifLooter): Достаёт координаты из фото пачкой и показывает на карте. (бесплатно, обновлено 2026-01)
- [MetaDetective](https://github.com/franckferman/MetaDetective): Сбор и анализ метаданных документов и фото. (бесплатно, обновлено 2026-12)
- [YouTube Metadata](https://mattw.io/youtube-metadata): Все открытые данные о видео, канале и плейлисте. (бесплатно)
- [YouTube Geofind](https://mattw.io/youtube-geofind/location): Видео YouTube, снятые рядом с выбранной точкой. (бесплатно)
- [Filmot](https://filmot.com): Поиск по субтитрам YouTube. (есть платное)
- [Upscayl](https://github.com/upscayl/upscayl): Увеличение картинок. ИИ дорисовывает детали, доказательством не считается. (бесплатно, обновлено 2026-12)

## Место съёмки (GEOINT)

- [Overpass Turbo](https://overpass-turbo.eu): Запросы к OpenStreetMap: «найди церковь рядом с АЗС и мостом». (бесплатно)
- [Quick Geolocation Search](https://cipher387.github.io/quickgeolocationsearch): Открывает одни координаты сразу в десятках карт и сервисов. (бесплатно)
- [SunCalc](https://www.suncalc.org): Положение солнца и теней: помогает определить время съёмки. (бесплатно)
- [MoonCalc](https://www.mooncalc.org): То же для Луны. (бесплатно)
- [ShadeMap](https://shademap.app): Тени от зданий и рельефа на заданное время. (есть платное)
- [PeakFinder](https://www.peakfinder.com): Панорама гор из любой точки: сверка линии горизонта. (есть платное)
- [Google Earth](https://earth.google.com/web): Спутник, 3D и исторические снимки. (бесплатно)
- [Copernicus Browser](https://browser.dataspace.copernicus.eu): Свежие снимки Sentinel. Заменил Sentinel Playground. (бесплатно)
- [Zoom Earth](https://zoom.earth): Погода и спутник почти в реальном времени. (бесплатно)
- [Wikimapia](https://wikimapia.org): Подписанные пользователями объекты на карте. (бесплатно)
- [GeoEstimation](https://labs.tib.eu/geoestimation): Нейросеть примерно угадывает место по фото. (бесплатно)
- [Picarta](https://picarta.ai): Определение места по фото с помощью ИИ. (есть платное · проверьте вручную)
- [Flightradar24](https://www.flightradar24.com): Самолёты в реальном времени. (есть платное · проверьте вручную)
- [GPSJam](https://gpsjam.org): Карта помех GPS по дням. (бесплатно)

## Соцсети и Telegram

- [Telepathy](https://github.com/prose-intelligence-ltd/Telepathy-Community): Архив и анализ открытых чатов Telegram. Проект переехал, ссылка новая. (бесплатно, обновлено 2026-12)
- [Maltego Telegram](https://github.com/vognik/maltego-telegram): Модуль Maltego для графов по Telegram. (бесплатно, обновлено 2026-12)
- [TGStat](https://tgstat.com/ru/search): Поиск по публикациям каналов и статистика. (есть платное · проверьте вручную)
- [Lyzem](https://lyzem.com): Поисковик по открытым каналам Telegram. (бесплатно)
- [Telesint](https://telesint.org): Поиск, в каких открытых чатах состоит аккаунт. Проверьте свой. (есть платное)
- [vk-osint-ru](https://github.com/OSINT-mindset/vk-osint-ru): Подборка приёмов и сервисов для ВКонтакте. Не обновлялась с 2023 года. (бесплатно, обновлено 2023-12 · давно не обновлялось)
- [ROSINT](https://rosint.dev): Анализ открытого профиля Reddit. (бесплатно)
- [SteamID](https://steamid.xyz): Данные профиля Steam. (бесплатно)
- [SteamHistory](https://steamhistory.net): Архив профилей Steam. (бесплатно · проверьте вручную)
- [gallery-dl](https://github.com/mikf/gallery-dl): Скачивает открытые галереи со множества сайтов. (бесплатно, обновлено 2026-12)
- [YouTube Comment Downloader](https://github.com/egbertbouman/youtube-comment-downloader): Выгрузка комментариев к видео в файл. (бесплатно, обновлено 2026-10)

## Домены, IP и сеть

- [Web-Check](https://github.com/lissy93/web-check): Полный отчёт о сайте. Есть онлайн-версия: web-check.as93.net. (бесплатно, обновлено 2026-12)
- [crt.sh](https://crt.sh): Поддомены по журналам сертификатов. Бывает недоступен. (бесплатно · проверьте вручную)
- [ViewDNS](https://viewdns.info): WHOIS, история IP, DNS. (есть платное)
- [Whoxy](https://www.whoxy.com): История WHOIS и обратный поиск по владельцу. (есть платное)
- [SecurityTrails](https://securitytrails.com): История DNS-записей. (есть платное · проверьте вручную)
- [urlDNA](https://urldna.io): Безопасный просмотр и разбор подозрительной ссылки. (есть платное)
- [Shodan](https://www.shodan.io): Поисковик по устройствам в интернете. Проверьте свой IP. (есть платное)
- [Censys](https://search.censys.io): Похож на Shodan, силён в сертификатах. (есть платное · проверьте вручную)
- [Netlas](https://netlas.io): Сканы интернета, домены и поддомены. (есть платное)
- [FOFA](https://en.fofa.info): Китайский аналог Shodan. (есть платное)
- [theHarvester](https://github.com/laramies/theHarvester): Почты, поддомены и имена по домену из открытых источников. (бесплатно, обновлено 2026-12)
- [SpiderFoot](https://github.com/smicallef/spiderfoot): Автоматический сбор из множества источников с веб-интерфейсом. (бесплатно, обновлено 2026-04)
- [BBOT](https://github.com/blacklanternsecurity/bbot): Рекурсивная разведка по домену. Часть модулей активна: только свои сайты или с разрешения. (бесплатно, обновлено 2026-12)
- [FinalRecon](https://github.com/thewhiteh4t/FinalRecon): Быстрая сводка по сайту. Только свои сайты или с разрешения. (бесплатно, обновлено 2026-10)
- [WiGLE](https://wigle.net): Карта точек Wi-Fi. Проверьте, есть ли там ваша сеть. (бесплатно)
- [Mitaka](https://github.com/ninoseki/mitaka): Расширение: проверка IP, домена или хеша из контекстного меню. (бесплатно, обновлено 2026-12)

## Поиск и архивы

- [Google: операторы](https://support.google.com/websearch/answer/2466433): Официальная справка: site:, кавычки, минус. (бесплатно)
- [Google Hacking Database](https://www.exploit-db.com/google-hacking-database): База готовых дорков. (бесплатно)
- [DorkSearch](https://dorksearch.com): Конструктор дорков. (есть платное)
- [Dorks Collections](https://github.com/cipher387/Dorks-collections-list): Списки дорков для разных поисковиков. (бесплатно, обновлено 2025-04)
- [Fagan Finder](https://www.faganfinder.com): Каталог специализированных поисковиков. (бесплатно)
- [Wayback Machine](https://web.archive.org): Старые версии страниц. (бесплатно)
- [archive.today](https://archive.is): Сохраняет копию страницы как доказательство. (бесплатно)
- [changedetection.io](https://github.com/dgtlmoon/changedetection.io): Следит за изменениями на страницах, ставится у себя. (бесплатно, обновлено 2026-12)
- [Visualping](https://visualping.io): То же, но онлайн. (есть платное)
- [Pinpoint](https://journaliststudio.google.com/pinpoint/about): Поиск по большим массивам документов, аудио и сканов. (бесплатно)
- [Datashare](https://datashare.icij.org): Локальный разбор документов от журналистов ICIJ. (бесплатно)

## Компании и реестры

- [Rusprofile](https://www.rusprofile.ru): Карточки компаний и связи (РФ). (есть платное)
- [Прозрачный бизнес](https://pb.nalog.ru): Официальная проверка организаций и ИП от ФНС. (бесплатно)
- [ЕГРЮЛ / ЕГРИП](https://egrul.nalog.ru): Официальные выписки ФНС. (бесплатно · проверьте вручную)
- [ГИР БО](https://bo.nalog.gov.ru): Бухгалтерская отчётность компаний. (бесплатно)
- [Картотека арбитражных дел](https://kad.arbitr.ru): Арбитражные споры организаций. (бесплатно)
- [Федресурс](https://fedresurs.ru): Существенные факты компаний и банкротства. (бесплатно · проверьте вручную)
- [ЕИС Закупки](https://zakupki.gov.ru): Госзакупки и контракты. (бесплатно · проверьте вручную)
- [Declarator](https://declarator.org): Публичные декларации должностных лиц. (бесплатно · проверьте вручную)
- [СПАРК-Интерфакс](https://spark-interfax.ru): Профессиональная аналитика по компаниям. (есть платное)
- [KontragentPro](https://kontragentpro.ru): Карточка компании или ИП по ИНН: ЕГРЮЛ, отчётность, банкротства, взыскания ФССП, госконтракты (РФ). (бесплатно)
- [YouControl](https://youcontrol.com.ua): Проверка компаний Украины. (есть платное · проверьте вручную)
- [OpenRegister](https://openregister.de): Компании Германии. (есть платное · проверьте вручную)
- [GLEIF](https://www.gleif.org): Мировой реестр кодов LEI: кто кем владеет. (бесплатно)
- [Реестры по странам](https://en.wikipedia.org/wiki/List_of_official_business_registers): Список официальных реестров компаний мира. (бесплатно)

## Криптовалюты

- [Blockchair](https://blockchair.com): Обозреватель многих блокчейнов. (есть платное · проверьте вручную)
- [Tonviewer](https://tonviewer.com): Обозреватель сети TON. (бесплатно)
- [Breadcrumbs](https://www.breadcrumbs.app): Граф движения средств. (есть платное · проверьте вручную)
- [Подборка Crypto OSINT](https://start.me/p/4KNrlb/cryptoblockchain-osint): Большой список ссылок по теме. (бесплатно · проверьте вручную)

## Графы и отчёты

- [Maltego](https://www.maltego.com): Стандарт для графов связей. (есть платное)
- [OSINTracker](https://osintracker.com): Граф расследования прямо в браузере. (есть платное)
- [Whiteboard](https://whiteboard.beer): Онлайн-доска для расследований. Личные данные туда лучше не вносить. (бесплатно)
- [Ubikron](https://www.ubikron.com): Сбор и связывание находок. (есть платное)
- [Kepler.gl](https://kepler.gl): Визуализация координат на карте. (бесплатно)
- [SankeyMATIC](https://sankeymatic.com): Диаграммы потоков, удобно для денег. (бесплатно)
- [VisiData](https://github.com/saulpw/visidata): Быстрый разбор больших таблиц в терминале. (бесплатно, обновлено 2026-12)
- [Код Адмиралтейства](https://en.wikipedia.org/wiki/Admiralty_code): Как оценивать надёжность источника и сведений. (бесплатно)

## Форензика и файлы

- [VirusTotal](https://www.virustotal.com): Проверка файлов и ссылок. Загруженное видят другие, личное не отправляйте. (есть платное)
- [ANY.RUN](https://any.run): Запуск подозрительного файла в песочнице. В бесплатной версии результат публичный. (есть платное)
- [Triage](https://tria.ge): Ещё одна онлайн-песочница. (есть платное · проверьте вручную)
- [Detect It Easy](https://github.com/horsicq/Detect-It-Easy): Определяет тип файла, упаковщик и компилятор. (бесплатно, обновлено 2026-12)
- [Autopsy](https://www.autopsy.com): Анализ дисков и образов. (бесплатно · проверьте вручную)
- [Eric Zimmerman's Tools](https://ericzimmerman.github.io): Разбор артефактов Windows. (бесплатно)
- [Volatility 3](https://github.com/volatilityfoundation/volatility3): Анализ дампа оперативной памяти. (бесплатно, обновлено 2026-12)
- [Hayabusa](https://github.com/Yamato-Security/hayabusa): Поиск угроз в журналах Windows. (бесплатно, обновлено 2026-12)
- [Chainsaw](https://github.com/WithSecureOpenSource/chainsaw): Быстрый поиск по журналам Windows. Проект переехал. (бесплатно, обновлено 2026-12)
- [Velociraptor](https://github.com/Velocidex/velociraptor): Сбор данных с множества компьютеров при инциденте. (бесплатно, обновлено 2026-12)
- [Plaso](https://github.com/log2timeline/plaso): Единая шкала событий из разных журналов. (бесплатно, обновлено 2026-11)
- [Awesome Incident Response](https://github.com/meirwah/awesome-incident-response): Каталог инструментов реагирования. (бесплатно, обновлено 2026-11)

## Защита себя

- [Google: удалить данные о себе](https://support.google.com/websearch/answer/12719076): Запрос на удаление телефона, адреса и почты из поиска. (бесплатно)
- [Blacklight](https://themarkup.org/blacklight): Какие трекеры стоят на сайте. (бесплатно)
- [Just What's The Data](https://justwhatsthedata.github.io): Коротко: какие данные собирают популярные сервисы. (бесплатно)
- [Canarytokens](https://canarytokens.org): Файлы и ссылки-приманки: сообщат, если кто-то залез в ваши данные. (бесплатно)

## Каталоги

- [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit): Лучшая отправная точка: описания, цены, инструкции. (бесплатно)
- [OSINT Framework](https://osintframework.com): Дерево сервисов по типу данных. (бесплатно)
- [Awesome OSINT](https://github.com/jivoi/awesome-osint): Самый известный список на GitHub. (бесплатно, обновлено 2026-12)
- [MetaOSINT](https://metaosint.github.io/table): Сводная таблица инструментов из многих списков. (бесплатно)
- [Malfrats OSINT Map](https://map.malfrats.industries): Интерактивная карта инструментов. (бесплатно)
- [DataTrace](https://www.datatrace-catalog.ru): Каталог на русском. (бесплатно)
- [HowToFind](https://github.com/HowToFind-bot/osint-tools): Каталог открытых программ. (бесплатно)
- [The Ultimate OSINT Collection](https://start.me/p/DPYPMz/the-ultimate-osint-collection): Популярная подборка на start.me. (бесплатно · проверьте вручную)
- [OSINT4ALL](https://start.me/p/L1rEYQ/osint4all): Ещё одна крупная подборка. (бесплатно · проверьте вручную)
- [OSINT Browser Extensions](https://github.com/The-Osint-Toolbox/OSINT-Browser-Extensions): Расширения браузера для OSINT. (бесплатно, обновлено 2026-12)
- [Social Media OSINT](https://github.com/OSINTVerseHQ/Social-Media-OSINT-Tools-Collection): Инструменты по каждой соцсети. (бесплатно, обновлено 2026-11)
- [OSINT of Russia](https://open.substack.com/pub/unishka/p/osint-of-russia): Открытые источники по России, на английском. (бесплатно)
- [Открытые источники: Украина](https://telegra.ph/Sajty-dlya-poiska-po-otkrytym-istochnikam-Ukraina-02-05): Сайты для поиска по Украине. (бесплатно · проверьте вручную)

## Обучение и практика

- [Bellingcat Challenge](https://challenge.bellingcat.com): Задачи от Bellingcat. (бесплатно)
- [OSINT Industries CTF](https://ctf.osint.industries): Соревновательные задачи по OSINT. (бесплатно · проверьте вручную)
- [TryHackMe](https://tryhackme.com): Комнаты по OSINT и безопасности. (есть платное)
- [Python for OSINT: 21 день](https://github.com/cipher387/python-for-OSINT-21-days): Курс Python для поиска информации. (бесплатно, обновлено 2026-01)
- [OSINT как аналитический процесс](https://teletype.in/@hateweb_bot/tY3UvnMAVgO): Статья: почему метод важнее программ. (бесплатно)
- [SOCMINT](https://teletype.in/@hateweb_bot/h_D7QfkLoys): Статья о данных из соцсетей. (бесплатно)
- [Инструменты GEOINT](https://teletype.in/@hateweb_bot/GEOINT): Статья о визуальной разведке. (бесплатно)
- [Email-форензика](https://teletype.in/@xxx_maverick/uyyCSAc9lxn): Как читать служебные заголовки писем. (бесплатно)
- [Google Dorks в OSINT](https://hacker-basement.com/2023/03/19/google-dorks-ispolzovanie-v-osint): Подробный разбор дорков. (бесплатно)
- [Время съёмки без метаданных](https://glas.su/kak-uznat-tochnoe-vremya-s-emki-foto-bez-metadannyh-06-13): Как установить время по содержанию снимка. (бесплатно)
- [Как начать расследование](https://telegra.ph/Kak-pravilno-nachat-rassledovanie-v-OSINTe-11-14): Статья для начинающих. (бесплатно · проверьте вручную)
- [Ошибки начинающего](https://telegra.ph/Dvenadcat-vkladok-i-ni-odnogo-vyvoda-oshibki-nachinayushchego-OSINT-issledovatelya-11-25): «Двенадцать вкладок и ни одного вывода». (бесплатно · проверьте вручную)
- [Как оформить результаты](https://telegra.ph/Otchetnost-Dokumentirovanie-rezultatov-rassledovaniya-07-04): Документирование расследования. (бесплатно · проверьте вручную)
- [Методичка по email](https://telegra.ph/Metodichka-po-rabote-s-email-adresami-12-11): Анализ почтовых адресов. (бесплатно · проверьте вручную)
- [Поиск по VK](https://telegra.ph/Razvedyvatelnyj-poisk-po-VK-11-15): Приёмы поиска во ВКонтакте. (бесплатно · проверьте вручную)
- [Overpass Turbo для чайников](https://telegra.ph/Overpass-turbo-dlya-chajnikov-03-26): Начните с этой статьи. (бесплатно · проверьте вручную)
- [Overpass Turbo: полный гид](https://telegra.ph/Overpass-Turbo-Polnyj-prodvinutyj-gid-dlya-OSINT-i-geoanaliza-01-07): Продолжение для продвинутых. (бесплатно · проверьте вручную)

## Не вошло намеренно

- **Вирусы и удалённый доступ** (sAINT, Rafel-Rat, MythosR4T, Fuddropper). Крадут пароли или дают контроль над чужим устройством. Такие сборки часто заражают и того, кто их скачал.
- **Фишинг** (PyPhisher, zphisher, TgPhisher, Storm-Breaker, Seeker). Поддельные страницы для кражи паролей и геопозиции. Это не OSINT.
- **Поиск по украденным базам** (stealerlogs.com, osintleak.com, боты для «пробива»). Данные получены незаконно, а ваш запрос может попасть в ту же базу.
- **Атаки и спам** (MegaMedusa, SMS-бомберы, рейд-ботнеты). DDoS, массовые жалобы и спам. За это бывает уголовная ответственность.
- **Слежка за людьми** (device-activity-tracker, гайды по сталкингу и доксингу). Скрытое наблюдение за человеком и публикация его личных данных.
- **Взломанный софт** (Кейгены, патчеры, архивы с файлообменников). Частый способ заразить компьютер.
