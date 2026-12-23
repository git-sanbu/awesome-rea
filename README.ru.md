# Awesome REA — Reverse Engineer Anything

![Awesome REA](assets/cover.svg)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · **Русский** · [العربية](README.ar.md) · [हिन्दी](README.hi.md)

**Разберитесь в программном обеспечении с помощью REA. Что вы построите?**

От устаревших игровых портов до небольшого инструмента выбора цвета — исследуйте общедоступные проекты с помощью Reverse Engineer Anything. Посмотрите, что было построено, какой вклад внес REA и что осталось непроверенным.

[Исследуйте и отмечайте коллекцию на GitHub](https://github.com/git-sanbu/awesome-rea) · [Программное обеспечение для поиска, цель или ключевые слова](https://awesome-rea-e7l.pages.dev/ru/) · [Отправить дело](https://github.com/git-sanbu/awesome-rea/issues/new?template=case_submission.yml)

**53 общественные дела** — Официальные презентации 7 и проекты сообщества 46 или авторские эксперименты. Обновлено: 2026-12-23. В каждом случае сохраняется своя дата рассмотрения источника.

> Источники рассмотрены; авторские тесты самостоятельно не перепроводятся.

[CHANGELOG](CHANGELOG.md) · [Localization (English)](LOCALIZATION.md)

Это издание является машинным переводом редакционной английской версии. Оригинальные цитаты остаются на исходном языке. Если формулировка неясна, обратитесь к английскому языку и связанным источникам.

## Популярные проекты

Снимок: 2026-11-03. Проекты каталога с рецензированием источника с минимумом 100 GitHub Stars, отсортированные по звездам. Stars указывают на внимание, а не на самостоятельное воспроизведение или готовность к производству. [Источники снимков](data/popularity.json).

| Проект/демо | GitHub Stars | Процесс и ограничения |
| --- | ---: | --- |
| [cranebeaker/coop-anything](https://github.com/cranebeaker/coop-anything) | 1837 | [Co-op Anything: исследование точек входа в многопользовательскую кампанию.](cases/ru/coop-anything.md) |
| [Caho1/open-claude-ui](https://github.com/Caho1/open-claude-ui) | 1666 | [Open Claude UI: документирование взаимодействия с рабочим столом и публикация повторно используемых компонентов пользовательского интерфейса.](cases/ru/open-claude-ui.md) |
| [Zfinix/eleven](https://github.com/Zfinix/eleven) | 961 | [Eleven: подключение управляемого агентом рабочего стола к REA](cases/ru/eleven.md) |
| [MiaAI-Lab/sparkDash](https://github.com/MiaAI-Lab/sparkDash) | 816 | [sparkDash: интеграция анализа REA в панель мониторинга для нескольких устройств.](cases/ru/sparkdash-rea.md) |
| [michaelshimeles/terminal](https://github.com/michaelshimeles/terminal) | 327 | [Terminal (formerly terminal-rs): рыночный терминал, получающий информацию о взаимодействиях TradingView.](cases/ru/terminal-rs.md) |
| [michaelshimeles/rec-rs](https://github.com/michaelshimeles/rec-rs) | 115 | [rec-rs: встроенный рекордер macOS в стиле OBS.](cases/ru/rec-rs.md) |

## Официальные витрины

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [DX-Ball: восстановление панорамирования стереозвука.](cases/ru/dx-ball.md) | Как положение на экране становится значением панорамирования звука? | [Первоисточник](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/dx-ball-sound-pan.md) |
| [Notion: отслеживание моста буфера обмена с форматированным текстом Electron](cases/ru/notion-clipboard.md) | Как веб-редактор записывает форматированный текст через буфер обмена рабочего стола? | [Первоисточник](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/notion-clipboard.md) |
| [TH04: восстановление углов кольца пули PC-98](cases/ru/th04.md) | Как пули равномерно распределяются по рингу и нацелены на игрока? | [Первоисточник](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/th04-bullet-ring.md) |
| [Aegis: находим алгоритм Android TOTP](cases/ru/aegis-totp.md) | Как рассчитывается шестизначный код входа каждые 30 секунд? | [Первоисточник](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/public/showcase/aegis/index.html) |
| [DownUnderCTF: восстановление уравнений проверки флагов](cases/ru/ductf-masked-squares.md) | Как можно восстановить проверку ввода без символов или исходного кода? | [Первоисточник](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/ctf-masked-squares.md) |
| [Проценты в калькуляторе Windows](cases/ru/windows-calculator-percent.md) | Почему действие % зависит от оператора? | [Первоисточник](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator) |
| [Скорость динозавра в веб-версии](cases/ru/dino-speed.md) | Может ли скорость превысить 13? | [Первоисточник](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed) |

## Игры

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [Desktop Games: портирование настольной игрушки на macOS и браузер](cases/ru/desktop-games-nostalgia.md) | Как можно понять и портировать интерпретатор Peter, дерево программ, взаимодействия и ресурсы? | [Первоисточник](https://github.com/ucodia/desktop-games-nostalgia/blob/27946dfe49d4a9b522dfe017c14eefbc0ca40b2a/README.md) |
| [Ski or Die: восстановление Snowball War в Rust](cases/ru/ski-or-die.md) | Как можно восстановить правила броска, столкновения, появления и подсчета очков из игры для DOS? | [Первоисточник](https://github.com/tuunanet/rea-ski-or-die-reconstruction/blob/0eac0671c90e21a16e663da7772b60710101ef7f/README.md) |
| [OpenBattlefield2: function-level Evidence for a Battlefield 2 client](cases/ru/openbattlefield2.md) | How can crosshair, HUD and binary-behavior research inform a traceable engine implementation? | [Первоисточник](https://github.com/Moxnatiy/OpenBattlefield2/blob/48078865c89ab6c3a98af8ecb06a40349b640e34/docs/functions/hud-crosshair.md) |
| [GunZRs: identifying a packing boundary before rebuilding from game data](cases/ru/gunzrs.md) | Как можно продолжить восстановление, если упакованный исполняемый файл не позволяет статическому восстановлению игровой логики? | [Первоисточник](https://github.com/OpenRsG/GunZRs/blob/485575b7451912ed1d62661c388663b08dce4faf/docs/formats.md) |
| [Co-op Anything: исследование точек входа в многопользовательскую кампанию.](cases/ru/coop-anything.md) | Как кампания может сохранить свои сценарии и стороны, позволяя при этом присоединиться второму игроку? | [Первоисточник](https://github.com/cranebeaker/coop-anything/blob/9e972b6d8e8aa62c53ad933cff3b64ae489e4ee3/games/command-and-conquer-3/NOTES.md) |
| [Open Scrantic: восстановление движка заставки Johnny Castaway в Rust](cases/ru/open-scrantic.md) | Как интерпретатор сценариев, расписание сюжетов и случайное поведение заставки 16-bit могут работать в современных системах? | [Первоисточник](https://github.com/glauberlima/open-scrantic/blob/8c049614158f2adb09e517ce9e29da89e8a3ac38/README.md) |
| [SmashSet Forever: сохранение японской бесплатной игры и её файлов сохранений](cases/ru/smashset-forever.md) | Как запустить игру на современных платформах и сохранить исходный формат файлов сохранений? | [Первоисточник](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools) |
| [Solar Realms Elite: сохранение игры для DOS BBS](cases/ru/solar-realms-elite.md) | Как сохранить под Linux игру для BBS, исходный код которой утерян? | [Первоисточник](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history) |
| [Веб-порт Sonic 1 документирует проверку подключения REA](cases/ru/sonic1-web-recomp.md) | Может ли REA подключиться к Ghidra при переносе Sonic 1 в браузер? | [Первоисточник](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea) |

## Приложения

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [Sketch (formerly paper-rs): бесконечный холст Rust, вдохновленный Paper.](cases/ru/paper-rs.md) | Как взаимодействие холста, макета и редактора может стать основой для независимого инструмента дизайна? | [Первоисточник](https://github.com/michaelshimeles/sketch/blob/af814b7ab2bd77328a906a1986a048c233e25f9c/README.md) |
| [rec-rs: встроенный рекордер macOS в стиле OBS.](cases/ru/rec-rs.md) | Как можно построить сфокусированный экран, камеру и диктофон? | [Первоисточник](https://github.com/michaelshimeles/rec-rs/blob/93dd4948cdc8919e8b444a5af0141cf7c3628e7c/README.md) |
| [Terminal (formerly terminal-rs): рыночный терминал, получающий информацию о взаимодействиях TradingView.](cases/ru/terminal-rs.md) | Как исследование взаимодействия графиков может помочь в создании независимого рыночного интерфейса Rust? | [Первоисточник](https://github.com/michaelshimeles/terminal/blob/0690de8c6c86e1939d9226a482ebe7476cc79156/README.md) |
| [Wispr Flow: разборка речевого ввода и небольшой локальный прототип](cases/ru/wispr-flow.md) | Как связаны запись, транскрипция, контекст и вставка? | [Первоисточник](https://github.com/az9713/wispr-flow-rea-teardown/blob/5edbe6fcf70bbb4594d565212a5ecc7b0c7dfe68/README.md) |
| [hexgrab: исследование палитры цветов PowerToys](cases/ru/hexgrab.md) | Как глобальные горячие клавиши, выборка пикселей и буфер обмена работают вместе? | [Первоисточник](https://github.com/iammukeshm/hexgrab/blob/511c58078776af4fb0d2e3601e098f98e9f90c9a/README.md) |
| [AdamTerm: исследование оболочки Ghostty и создание терминала](cases/ru/adamterm.md) | Как разделены ядро терминала, собственные окна, меню и сервисы? | [Первоисточник](https://github.com/AdamLinCodes/AdamTerm/blob/5278f12a7e885c793bbf5aeb567950fa17798ba5/README.md) |
| [Ledger Reborn: локальный реестр, основанный на исследовании QuickBooks](cases/ru/ledger-reborn.md) | Как рабочие процессы учета на рабочем столе могут информировать независимое локальное приложение? | [Первоисточник](https://github.com/lxistired/ledger-reborn/blob/d7f6b8a1f4ad6c4ae8b10100d1c93cf15940c21d/README.md) |
| [DiskLens: проверка алгоритмов сканирования диска и древовидной карты в выпущенном двоичном файле](cases/ru/disklens.md) | Как можно проверить сканирование диска, древовидные карты и обнаружение дубликатов перед созданием нового интерфейса? | [Первоисточник](https://github.com/KarlssonChristoffer/DiskLens/blob/c7d67f4b084b408d9b3e1bb22ee8723727494488/README.md) |
| [Hyper3D: от захваченных веб-пакетов к независимому прототипу 3D](cases/ru/hyper3d-clone.md) | Как наблюдения интерфейса и API могут дать информацию прототипу, который экспортирует модели 3D? | [Первоисточник](https://github.com/payswapdotorg/hyper3d-clone/blob/b8a3f5fcfb5774c615b1f30372b346274b6e136f/README.md) |
| [Open Claude UI: документирование взаимодействия с рабочим столом и публикация повторно используемых компонентов пользовательского интерфейса.](cases/ru/open-claude-ui.md) | Как правила композиции ввода, прокрутки и взаимодействия с рабочим столом могут информировать повторно используемые компоненты интерфейса? | [Первоисточник](https://github.com/Caho1/open-claude-ui/blob/c1f923ae0051a871941b98a0e2e3183a545e6a85/code-examples/RichComposerWithMentions.tsx) |
| [Screen Studio: отделение статического контроля от регистрации и экспорта доказательств](cases/ru/screenstudio-research.md) | Как можно хранить данные Electron и встроенных помощников отдельно от доказательств записи, экспорта и совместимости? | [Первоисточник](https://github.com/Royo-Qiao/screenstudio-rea-research/blob/01ef9c96ad7dfc86023fa9254ee96fdfb73d6720/docs/evidence.md) |
| [DESIGN:OS Studio: независимая настольная студия, которая читает и записывает файлы Figma .fig](cases/ru/design-os-studio.md) | Как читать и записывать контейнеры Figma .fig и заново реализовать поведение редактора в независимой настольной студии? | [Первоисточник](https://github.com/jangtrinh/design-os-studio/blob/df14c593e86edcc039adc2c67067bf8db64e9e84/docs/specs/v0.6/E1-4-styles-hold-variable-aliases.md) |
| [chkntfs: проверка операций восстановления NTFS в Linux](cases/ru/chkntfs.md) | Как утилита проверки NTFS для Linux может подтвердить работу операций восстановления? | [Первоисточник](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy) |

## Аппаратное обеспечение и совместимость

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [VSL-DSP: применение результатов библиотек поставщиков к инструментам DSP аудио](cases/ru/vsl-dsp.md) | Как контроллер поставщика обнаруживает устройства, регистрирует параметры и представляет коэффициент усиления? | [Первоисточник](https://github.com/grisuno/VSL-DSP/blob/e619f0877ffca3c183be37cdd9474f2d7e348ad5/README.md) |
| [Virtual Desktop Streamer: порт Linux через заменяющий уровень платформы.](cases/ru/vd-streamer-linux.md) | Как можно перенести захват, кодирование, звук и ввод в Linux, сохранив при этом библиотеку протоколов? | [Первоисточник](https://github.com/cudanexus/vd-streamer-linux/blob/e65c302f13639f044742bdc4951ab1a424c1c929/README.md) |
| [Pixel Watch: помощник по передаче обслуживания eSIM, основанный на анализе сопутствующих APK](cases/ru/watch-esim-helper.md) | Как отдельный помощник может найти и открыть существующий поток загрузки Watch-eSIM сопутствующего приложения? | [Первоисточник](https://github.com/AllMySlop/pixel-watch-esim-writer/blob/a097e819556430bd98c1e7a797016209839c9b1b/README.md) |
| [PicoPrint: подключение мобильного термопринтера к печати Windows](cases/ru/picoprint.md) | Когда драйвер подключается, но не печатает, как можно найти различия в рукопожатии? | [Первоисточник](https://github.com/bigtower17/picoprint/blob/2a366129ffd21b2c8238608caa060efa957e00d7/README.md) |
| [V5VPN: исследование протокола для портала с ограниченной областью и туннельного клиента.](cases/ru/v5vpn-rea-client.md) | Как аутентификация, обнаружение ресурсов и исследование соединений могут предоставить информацию независимому клиенту с ограниченной областью действия? | [Первоисточник](https://github.com/hygkui/v5vpn-rea-client/blob/9a82b4029feae8e9c5031197b3a448b723684d36/README.md) |
| [iCSee localmod: отслеживание команд камеры с сохранением штатных драйверов](cases/ru/icsee-localmod.md) | Как исследование собственных команд может обеспечить локальное управление камерой, сохраняя при этом рабочие драйверы и запись на SD-карту? | [Первоисточник](https://github.com/Vittuu/icsee-localmod/blob/52f0ca06064faa2e62ee6d9c600f048bd1768207/docs/REA-GHIDRA-WORKFLOW.md) |

## Анализ и оценка

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [OpenBSD netcat: статический анализ поставляемого ELF](cases/ru/netcat-analysis.md) | Какие реализации сети, прокси-сервера и безопасности входят в поставляемый двоичный файл netcat? | [Первоисточник](https://github.com/NullLabTests/OpenBSD_netcat_REA/blob/cc1870d34e83bad0b8a6ca2489f6fa177efa6a2a/README.md) |
| [REA on REA: исследование инструмента и тестирование прогнозов](cases/ru/rea-on-rea.md) | Как REA выбирает поставщика встроенного анализа и обнаруживает недоступного поставщика? | [Первоисточник](https://github.com/az9713/REA-demo/blob/d01fc8ac812abaddae85e86f7ff116cd8b9b52c3/README.md) |
| [rea-groundtruth: проверка слепых зон анализа по известному источнику](cases/ru/rea-groundtruth.md) | Отражает ли отчет об отсутствии вызовов или окон IPC приложение или пробел в анализе? | [Первоисточник](https://github.com/UnknownHacker1/rea-groundtruth/blob/5b48f366368c9fbe2abaaab810aba6814c27190b/README.md) |
| [rea-lab: оценка вклада REA в реверс-инжиниринг Windows](cases/ru/rea-lab.md) | Как добавление REA повлияет на успешность работы агента, время и стоимость? | [Первоисточник](https://github.com/pablodiazjorge/rea-lab/blob/db3e90f60700cf7ad3d4149ddcc95a9389a63a2b/README.md) |
| [bzip2: проверка результатов очищенного двоичного кода по символьной сборке](cases/ru/bzip2-groundtruth.md) | Как можно найти функцию из выходной строки и проверить ее отношения вызовов? | [Первоисточник](https://github.com/morluto/rea/discussions/2254) |
| [Локальная модель 27B: меньший список инструментов MCP позволяет выполнять функциональный анализ.](cases/ru/local-model-mcp.md) | Как описания и анализ инструментов REA могут вписаться в контекст 32K локальной модели? | [Первоисточник](https://github.com/morluto/rea/discussions/3098) |
| [Open-source REA Lab: закрепление артефакта npm и анализ его входного фрагмента](cases/ru/opensource-rea-lab.md) | Как можно идентифицировать артефакт выпуска, прежде чем ответить на вопрос об ограниченном входном файле? | [Первоисточник](https://github.com/martinlofranodeoliveira/opensource-rea-lab/blob/f1496d87bf196d637ba1a69d33a9fced7774f2df/analyses/rea-agents-6.4.0/README.md) |

## Обучение и воспроизводство

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [rea-playbook: превращение Electron Evidence в отчет и реконструкцию](cases/ru/rea-playbook.md) | Как большой JSON Evidence может стать читаемыми фактами и проверенной реконструкцией? | [Первоисточник](https://github.com/jinshi666888/rea-playbook/blob/0ad65a85139025f32402be13ed64c8003e39b00a/README.md) |
| [ReaFuse: combining two libraries after investigating their behavior](cases/ru/reafuse.md) | How can two projects become behavior specifications and then a new combined tool? | [Первоисточник](https://github.com/sickpyramid/ReaFuse/blob/c64502a2827832c042d894ba90dc678a95772cb1/README.md) |
| [REA in Spanish: реконструкция валидатора ключей, принадлежащего автору.](cases/ru/rea-spanish-lab.md) | Как можно восстановить и сверить правило приемки небольшой урезанной программы с оригиналом? | [Первоисточник](https://github.com/harkiventures/rea-muestra-gratuita/blob/210febeb7b43392b3d09147695e7a193c5c4de5d/practica/verificador-reconstruido.py) |

## Инструменты и интеграции

| Проект/демо | Вопрос | Первоисточник |
| --- | --- | --- |
| [sparkDash: интеграция анализа REA в панель мониторинга для нескольких устройств.](cases/ru/sparkdash-rea.md) | Как веб-интерфейс может отправлять длительные удаленные задания REA и загружать большие результаты по требованию? | [Первоисточник](https://github.com/MiaAI-Lab/sparkDash/blob/be35be9f594c65a3324f1d97ace58668d3a22068/README.md) |
| [REA Safe Agent: проведение статического анализа между двумя изолированными процессами.](cases/ru/rea-safe-agents.md) | Как агент может запросить REA, если доступ к входным данным, инструментам хоста и запросам моделей остается ограниченным? | [Первоисточник](https://github.com/dagoSte/rea-safe-agents/blob/c6f45cd27f1ed8ca774d5438d86d4b4f81c484fe/docs/validation.md) |
| [REA Studio: представление инструментов MCP и запись Evidence в локальном веб-интерфейсе.](cases/ru/rea-studio.md) | Как локальный интерфейс может предоставить доступ к установленным инструментам REA и сделать их данные и ограничения доступными для чтения? | [Первоисточник](https://github.com/theyishaik-lab/rea-studio/blob/aee05c85c45bbbaf3b50f3527d216702365b8cf2/server/rea.js) |
| [dsh-rea: сохранение контрактов MCP и предоставление инструментов по запросу.](cases/ru/dsh-rea.md) | Как адаптер может сохранить контракты вышестоящих инструментов, не допуская при этом неиспользуемых схем в каждом запросе агента? | [Первоисточник](https://github.com/JeremyWangCY/dsh-rea/blob/6f4f0fb52533664baa98adb7bd50f20492bfb7e7/verification/README.md) |
| [App X-Ray: преобразование результатов REA в отчеты о приложениях, которыми можно поделиться](cases/ru/app-xray.md) | Как статическое свидетельство REA может стать читаемым отчетом о компонентах и разницей между версиями? | [Первоисточник](https://github.com/Eliot5566/app-xray/blob/66a7b06fb45d99e0e1d1dbcf221856a62639faab/src/core/rea.ts) |
| [Eleven: подключение управляемого агентом рабочего стола к REA](cases/ru/eleven.md) | Как агент может проверять двоичный файл, в то время как навигация и редактируемые аннотации остаются видимыми в общей рабочей среде? | [Первоисточник](https://github.com/Zfinix/eleven/blob/9fb1042696a0e0a3387e3c3317b6e697013ae835/app/src/bridge/reaProxy.ts) |
| [pig-rea: среда REA фиксированной версии для PiG](cases/ru/pig-rea.md) | Как обеспечить одну и ту же версию REA в локальной интеграции? | [Первоисточник](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go) |
| [crashlens читает записи о сбоях Linux с помощью REA](cases/ru/crashlens.md) | Как получить из сохранённых данных сбоя отчёт с проверяемыми доказательствами? | [Первоисточник](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works) |

## Какие случаи включены?

Публичный первоисточник должен явно показывать использование REA, конкретный вопрос, процесс и результат. Анализ, самостоятельное внедрение и историческая работа отнесены отдельно. Неудачные эксперименты, оценки и реализованные интеграции REA приветствуются. Инструментальные внедрения, зеркала и нереализованные планы исключены.

[Содействие](CONTRIBUTING.md) · [REA FAQ (English)](ABOUT.md) · [Исходные записи](SOURCES.md) · [Открыть данные дела](data/cases.json)

[Требования к установке и версии см. в исходном проекте REA.](https://github.com/morluto/rea)

Коллекция независимого сообщества, курируемая Sanbu. Не связан с добывающим проектом REA.

Независимое редакционное резюме. Кредит принадлежит первоначальным авторам. Целевое программное обеспечение, установщики и полный вывод декомпилятора здесь не перераспределяются. [MIT](LICENSE).
