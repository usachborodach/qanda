# iptables

- Что это:
  - классическая userspace-утилита для управления правилами **netfilter** (фреймворк в ядре Linux), которые фильтруют, транслируют и модифицируют сетевые пакеты на уровнях L3/L4. 
  - В современных дистрибутивах iptables заменяется на **nftables**, но `iptables-nft` — совместимый слой, и знание iptables всё ещё обязательно.

- Три уровня иерархии (снизу вверх)
  - **Правило (rule)** — одно условие + target (действие). Пример: «если tcp dport 22 → ACCEPT».
  - **Цепочка (chain)** — упорядоченный список правил. Пакет идёт сверху вниз, срабатывает **первое совпавшее** правило, дальше target решает судьбу.
  - **Таблица (table)** — набор цепочек, сгруппированных по функции: filter, nat, mangle, raw, security.
  - **Хук (hook)** — точка в ядре (netfilter), где пакет встречается с iptables: PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING.
  - Таблица — это «столбец» (функция), цепочка — «строка» (точка пути). На пересечении — правила.

- Пять таблиц (функции)
  - **raw** — обход conntrack (target `NOTRACK`). Работает **до** отслеживания соединений.
  - **mangle** — модификация заголовков: TTL, TOS, MARK, TCP MSS.
  - **nat** — трансляция адресов/портов: SNAT, DNAT, MASQUERADE, REDIRECT.
  - **filter** — фильтрация: ACCEPT, DROP, REJECT. **Дефолтная таблица**, если `-t` не указан.
  - **security** — маркировка для SELinux (SECMARK).

- Пять встроенных цепочек (точки пути)
  - **PREROUTING** — пакет только пришёл на интерфейс, routing decision ещё не было.
  - **INPUT** — пакет адресован локальной машине.
  - **FORWARD** — пакет транзитный (не нам, но через нас).
  - **OUTPUT** — пакет сгенерирован локально.
  - **POSTROUTING** — пакет готов уйти с интерфейса, routing decision уже было.

- Матрица: какие таблицы есть в каких цепочках
  - **PREROUTING**: raw → mangle → nat
  - **INPUT**: mangle → filter → security
  - **FORWARD**: mangle → filter → security
  - **OUTPUT**: raw → mangle → nat → filter → security
  - **POSTROUTING**: mangle → nat
  - Запомнить: `raw` — только там, где **до** conntrack (PREROUTING, OUTPUT). `nat` — только там, где меняются адреса (PREROUTING, OUTPUT, POSTROUTING). `filter` — только там, где решается судьба пакета (INPUT, FORWARD, OUTPUT). `mangle` — везде. `security` — INPUT, FORWARD, OUTPUT.

- Путь пакета — как это работает вместе
  - **Входящий пакет к локальной машине**: NIC → PREROUTING (raw→mangle→nat) → routing → INPUT (mangle→filter→security) → локальный процесс.
  - **Транзитный пакет (forwarding)**: NIC → PREROUTING (raw→mangle→nat) → routing → FORWARD (mangle→filter→security) → POSTROUTING (mangle→nat) → NIC.
  - **Локально сгенерированный пакет**: процесс → OUTPUT (raw→mangle→nat→filter→security) → POSTROUTING (mangle→nat) → NIC.
  - На каждом хуке пакет проходит таблицы в фиксированном порядке, в каждой таблице — цепочку с этим именем, в цепочке — правила сверху вниз до первого совпадения.

- Чем `raw` отличается от `INPUT` (частый вопрос)
  - **`raw` — это таблица**, **`INPUT` — это цепочка**. Это **разные измерения**, их нельзя сравнивать напрямую.
  - `raw` отвечает на вопрос «отслеживать ли соединение» (NOTRACK), работает **до** conntrack, есть только в PREROUTING и OUTPUT.
  - `INPUT` — хук для пакетов, адресованных локальной машине. В нём обрабатываются таблицы mangle, filter, security, но **не raw** (её там нет).
  - Аналогия: `raw` — «отдел ранней обработки», `INPUT` — «входная дверь». Отдел работает **до** двери, а не внутри неё.

- Targets (действия в правилах)
  - **Терминальные**: `ACCEPT` (пропустить), `DROP` (молча отбросить), `REJECT` (отбросить с ICMP/RST).
  - **Не терминальные**: `LOG` (залогировать и продолжить), `MARK` (пометить), `NOTRACK` (в raw, отключить conntrack).
  - **Переходы**: `JUMP` (`-j` в пользовательскую цепочку), `RETURN` (вернуться в предыдущую), `GOTO` (`-g` в другую встроенную).
  - **NAT**: `SNAT`, `DNAT`, `MASQUERADE`, `REDIRECT`.
  - **Политика цепочки** (`-P INPUT DROP`) — дефолтное действие, если ни одно правило не совпало. Не путать с правилом.
