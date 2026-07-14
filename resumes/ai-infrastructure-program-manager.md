# AI Infrastructure Program Manager / AI Platform Program Manager

Резюме для hh.ru / LinkedIn / AI-assisted screening  
Целевая роль: AI Infrastructure Program Manager / AI Platform Program Manager

Медведев Иван

Контакты: доступны в hh.ru / по запросу  
Проживает: Екатеринбург / Белград  
Готов работать удалённо, готов к редким командировкам

## Желаемая должность

AI Infrastructure Program Manager / AI Platform Program Manager

## Коротко для первого экрана

- Цель: AI Infrastructure Program Manager / AI Platform Program Manager для internal AI infrastructure, AgentOps, knowledge automation и self-hosted agent platforms.
- 3 доказательства релевантности: self-hosted AI-agent pet-lab 2026; infrastructure/platform/delivery background в mission critical fintech; опыт технических программ с миграциями, CI/CD, cutover, risk/readiness.
- AI proof: MemVault, Git-backed Markdown external memory, Basic Memory/MCP, OpenClaw, AgentOps policies, SQLite FTS5, local STT contour, Docker/Linux; MemVault repo около 1.3 GB и 10 893 файлов imports/llmchat.
- Business proof: сдерживание роста вычислительных мощностей и бюджета почти на год, утилизация 83% -> 99%, CPU actual usage Kubernetes 15% -> 80%, production update effort -20%, test release process +50%.
- Scale proof: 90+ человек в стриме, 6 команд, 3000+ VM, 15+ Kubernetes-кластеров, 100+ микросервисов, 30-40 релизов в квартал.
- Честная рамка AI: personal engineering pet-lab / prototype; не production enterprise AI platform, не enterprise RAG, не commercial AI product и не production MLOps.

## Специализации

AI Infrastructure Program Manager  
AI Platform Program Manager  
AgentOps / Knowledge Automation Platform Lead  
Technical Program Manager — Infrastructure / Platform

## Профессиональный профиль

Technical / Infrastructure Program Manager с сильной базой в infrastructure/platform/delivery и практическим hands-on pet-lab опытом в AI infrastructure, external memory, semantic retrieval, agent runtime и AgentOps.

AI-направление развиваю через личный self-hosted lab: Git-backed Markdown external memory, MemVault, Basic Memory/MCP semantic discovery layer, OpenClaw agent runtime, AgentOps policies, LLM chat ingestion pipeline with SQLite FTS5, local STT contour и supporting Docker/Linux infrastructure. Фокус — durable memory, MCP/retrieval layer, ingestion pipeline, agent runtime, governance/runbooks и безопасная модель работы агентов с файлами и знаниями.

Основной профессиональный опыт — управление infrastructure/platform/delivery программами в mission critical IT-среде: infrastructure lifecycle, CI/CD migration, Kubernetes/VM-инфраструктура, platform engineering, production readiness, capacity planning, кросс-командная координация, управление рисками и зависимостями. Это не AI fantasy: AI-пет-проект опирается на реальный опыт эксплуатации платформ, delivery-конвейеров, инфраструктурных миграций и командной координации.

## Ключевые компетенции

AI Infrastructure; AI Platform; AgentOps; Agentic Systems; External Memory; Semantic Retrieval; MCP; Git-backed Knowledge Base; Markdown-first Knowledge Architecture; Self-hosted Infrastructure; Docker/Linux Operations; LLM Chat Ingestion; SQLite FTS5; Local STT; Platform Engineering; Infrastructure Transformation; CI/CD; Kubernetes; VM Infrastructure; Technical Program Management; Cross-functional Coordination.

## AI / self-hosted pet-lab

### 2026 — Owner / architect / operator pet-lab платформы

Личный инженерный проект для изучения AI infrastructure, agentic systems, external memory и self-hosted automation.

**Контекст**

Нужна была управляемая личная AI-инфраструктура, где LLM-агенты могут работать не только с коротким chat-context, а с долговременной внешней памятью, импортами диалогов, curated notes, semantic search и воспроизводимыми правилами работы.

**Моя роль**

Спроектировал архитектуру pet-lab платформы: Git/Markdown как source of truth, Obsidian как human UI, Basic Memory/MCP как semantic discovery layer, OpenClaw как agent runtime, skills/runbooks как governance layer.

Отвечал за архитектурные решения, развертывание, troubleshooting, правила безопасной агентной работы, импорт LLM-диалогов, нормализацию знаний, логику работы агентов, их проектирование и отладку.

**Компоненты и масштаб**

- MemVault repo около 1.3 GB;
- 10 893 файлов в imports/llmchat;
- 15 daily notes, 35 entity notes, 21 record notes, 4 summaries;
- OpenClaw VM contour;
- OMV/home-lab host;
- Docker/nginx;
- Basic Memory/MCP layer;
- llmchat converter with SQLite FTS5;
- local STT contour;
- n8n/Nextcloud/home-lab как supporting infrastructure.

**Ключевые решения**

- Спроектировал MemVault как Markdown-first external memory с Git source of truth.
- Ввел governance model: note types, templates, lifecycle import -> daily -> record -> summary -> entity.
- Интегрировал Basic Memory/MCP как semantic layer поверх Markdown corpus, не заменяя canonical storage.
- Развернул и описал OpenClaw self-hosted runtime с VM separation, workspace memory и handoff в MemVault.
- Спроектировал PetOps agent: Advisor + Executor, safe-read/safe-write/guarded-change/high-risk action classes.
- Адаптировал llmchat-knowledge-converter: Markdown normalization, SQLite FTS5, delta import, retrieval-ready corpus.
- Поднял supporting self-hosted infrastructure на OMV/Docker/nginx; подготовил n8n/Nextcloud как элементы automation/storage layer.
- Задокументировал local STT migration Whisper -> GigaAM v3 ONNX как часть voice-to-agent interface.
- Спроектировал MemOps agent как оператора базы знаний: поиск, фиксация заметок, нормализация записей, извлечение сущностей и передача устойчивых знаний в durable memory.
- Заложил модель изолированных agent workspaces: отдельные рабочие пространства, контексты, политики доступа и сценарии взаимодействия.
- Сформировал roadmap proactive agents: календарное планирование, напоминания, регулярная обработка знаний, контроль задач и извлечение полезных действий из накопленной базы через управляемую проактивность.

**Результаты**

- Создан рабочий Git-backed knowledge corpus с governance, импортами, semantic layer и агентными правилами.
- MemVault стал canonical memory layer для личных знаний и LLM-диалогов.
- Basic Memory/MCP используется как semantic discovery layer.
- Подготовлена agent operations model для OpenClaw/PetOps.
- Создан retrieval/data-ingestion контур для LLM chat exports.
- Сформирована практическая база для дальнейшего career agent / AI-enabled knowledge workflow.
- MemOps выделен как основной интерфейс к MemVault для поиска, записи, структурирования и нормализации знаний без прямой ручной работы с файлами.
- Сформирована концепция multi-agent workspace isolation: отдельные агенты и рабочие пространства для разных пользователей/друзей, с разделением контекста, данных и сценариев применения.

**Статус компонентов**

Implemented / working:
- Git-backed knowledge corpus;
- MemVault как canonical memory layer;
- Basic Memory/MCP как semantic discovery layer;
- LLM chat ingestion и retrieval/data-ingestion contour with SQLite FTS5;
- Docker/Linux supporting infrastructure;
- local STT migration Whisper -> GigaAM v3 ONNX documented.

Partially implemented / designed:
- OpenClaw/PetOps agent operations model;
- MemOps interface for knowledge search, capture, structuring and normalization;
- isolated agent workspaces.

Planned roadmap:
- Nextcloud/CalDAV-based planning;
- proactive agents;
- managed initiative boundaries and regular extraction of useful actions from knowledge base.

**Ограничения**

- Проект не production и не enterprise deployment.
- Часть компонентов implemented, часть partially implemented/design.
- PetOps имеет policy/prompt/runbooks, но не подтвержден как стабильный production agent.
- Semantic search в converter частично in-progress.
- MemOps и изолированные workspaces корректно описывать как designed/partially implemented.
- Календарный агент, Nextcloud/CalDAV-based planning и тонкая настройка проактивности — planned roadmap, не текущий результат.
- Не заявлять как production-ready personal assistant platform, production AI platform, enterprise RAG, commercial AI product, stable multi-agent production system, собственную разработку Basic Memory, production MLOps или fully automated career agent.

## Опыт работы

### Август 2025 — настоящее время — Platform Infrastructure & DevOps Lead / Руководитель инфраструктуры и DevOps стрима, Иннотех, Группа компаний

Mission-critical платформенный стрим в крупной финтех-организации.

**Зона ответственности**

- Инфраструктурное направление и развитие delivery-конвейера, DevSecOps.
- Инфраструктура по полному жизненному циклу: планирование, бюджетирование под потребности проектов, рост нагрузки, изменение архитектуры и требований, получение инфраструктуры, развертывание и настройка системного и прикладного ПО, передача в эксплуатацию.
- DevOps-команда: приоритизация задач, планирование спринтов и кварталов, контроль качества, эскалации, ключевые проекты и изменения.
- Сквозные CI/CD и инфраструктурные изменения от требований и оценки до передачи в эксплуатацию.
- Кросс-командная координация продуктовых команд, архитекторов, разработки, сопровождения и проектного контура.

**Масштаб**

- организация финтех 10000+ человек;
- стрим 90+ человек;
- 6 команд: 4 продуктовых, 1 DevOps и 1 онбординг;
- 3000+ VM, 15+ Kubernetes-кластеров, 100+ микросервисов;
- суммарная нагрузка 100 000 RPS, availability 99,999%, mission critical level;
- 13 подсистем, 2500+ вариантов конфигураций и программных компонентов;
- 4 магистральных пайплайна, десятки сборок ежедневно, 30-40 релизов в квартал.

**Ключевые действия и результаты**

- Собрал единую структуру и целостную картину инфраструктуры из выгрузок облака, иерархии каталогов в Git и inventory-файлов.
- Разработал каталог типовых sizing-компонентов платформы под нагрузку и внедрил его в операционные процессы стрима.
- Разработал стандарт инженерных практик микросервисных компонентов: sizing, параметры отказоустойчивости, соответствие стратегиям деплоя.
- Спроектировал автоматизацию применения инженерного стандарта внутри CI/CD-процесса с AI-агентом; это AI-assisted quality gate, не production AI platform.
- Разработал сквозной процесс изменения инфраструктуры с ролями, точками входа, контрольными точками и ускоренным путем для проблемных кейсов.
- Оптимизировал инфраструктуру: эффективность утилизации выросла с 83% до 99%, CPU actual usage Kubernetes НТ и prod — с 15% до 80%.
- Остановил раздувание вычислительных мощностей и бюджета почти на год.
- Около 30% инфраструктуры описали в IaC и стали применять для крупного setup, экономя время работ.
- Убрал проблему незапланированной или отсутствующей инфраструктуры как класс, количество VM выросло с 2000 до 3000+.

### Апрель 2022 — Август 2025 — Team Lead / Integration Services Lead -> DevOps Team Lead, Иннотех, Группа компаний

Сначала лидировал команду интеграционных сервисов: типовые и нетиповые интеграции, SLA, обращения, консультации, документация, эскалации. Затем руководил DevOps-командой платформы: производственный процесс, CI/CD, поставки, инфраструктурные изменения.

**CI/CD migration**

Отвечал за план миграции, сроки, декомпозицию этапов, управление рисками, задачи DevOps-инженерам и продуктовым командам, готовность MVP, обучение команд и передачу процесса в сопровождение. Сам взял аналитическую функцию, разобрал старый и новый конвейер, подготовил целевой pipeline и разработал/отладил MVP-пайплайны.

Результаты:
- план выполнен в 6-месячный срок;
- реализованы необходимые CI/CD-функции с минимальным влиянием на релизный процесс: 1 простой 3 дня;
- мигрировано 6 команд;
- на первом этапе мигрировали 4 магистральных пайплайна;
- старый стек полностью выведен из эксплуатации;
- миграция не повлияла на сроки проектных релизов команд.

**Dedicated DevOps/platform service**

Сформировал выделенную DevOps-команду из инженеров, ранее распределенных по продуктовым командам, без провала текущего delivery. Выстроил сервисную модель для продуктовых команд, унифицировал CI/CD-практики, повысил взаимозаменяемость инженеров и снизил трудоёмкость релизных операций.

Результаты:
- запуск команды за 1 квартал;
- аварийность тестовых сред снижена в 2 раза;
- production update effort снижен на 20%;
- релизный процесс на тестовых средах ускорен на 50%;
- 2500+ вариантов компонентов и конфигураций уместили в 4 магистральных пайплайна.

**Migration VMware/RHEL -> OpenStack/AstraLinux**

Отвечал за планирование, сроки, декомпозицию миграции по подсистемам, координацию продуктовых команд, аналитиков, тестирования, сопровождения и инфраструктурных подразделений; управлял рисками производительности, эскалациями и готовностью сред к cutover.

Результаты:
- миграция пользовательской нагрузки выполнена за 6 месяцев вместо исходной оценки 9 месяцев;
- работы выполнены без аварий 1-2 категории;
- развернуто и сконфигурировано 1500+ VM на новом стеке;
- проведено 6 нагрузочных тестов СУБД; для высоконагруженной части согласован bare metal, для остальной — повышенные IOPS на VM.

**Onboarding function**

Управлял кросс-функциональной командой 8 человек, отвечал за SLA по типовым интеграциям, обращениям и консультациям, приоритизировал backlog, распределял задачи между ролями, строил процессы обработки задач и обновления документации.

Результаты:
- 20-40 интеграций в неделю;
- 95% заявок обрабатывались в срок при сохранении численности команды;
- аварии по интеграциям в prod снижены в 2 раза при росте потока изменений;
- автоматизированы создание заявки по шаблону, создание файла конфигурации в конструкторе, валидация конфигураций при подготовке поставки.

### Ноябрь 2020 — Апрель 2022 — Руководитель департамента управления данными и web-сервисов / Head of Internal Systems Development, Франчайзинговая сеть Галамарт

Руководил департаментом системной разработки: кросс-функциональные команды, технические лидеры, портфель проектов, внутренние бизнес-системы. Стабилизировал работу департамента после ухода ключевого лидера, разделил большую команду на управляемые продуктовые направления, выстроил приоритизацию и процессы delivery.

Результаты:
- внедрил infrastructure/engineering practices: self-hosted/AWS, IaC, CI/CD, Git flow, DBVC;
- число аварий на web-сервисах снизилось примерно в 3 раза за полгода;
- развитие мониторинга продуктов и метрик доступности позволило управлять инцидентами;
- организовал перевод BI/QlikView на данные КХД, запустил слой проверок DQ и миграцию управленческой отчетности на EDW.

### Июнь 2020 — Ноябрь 2020 — Руководитель проектов, Франчайзинговая сеть Галамарт

Управлял проектами разработки внутренних web-сервисов для бизнес-функций: сбор требований, приоритизация с бизнесом, управление разработкой, ожиданиями, сроками, приемкой и внедрением.

### Март 2018 — Май 2020 — Менеджер проекта, ООО «Информсвязь Сервис»

Проектное управление в IIoT: железо, frontend, backend, серверное ПО, web, электроника, системная интеграция, проектирование. Сводил требования заказчика, технические и ресурсные ограничения, интересы бизнеса и команду для получения результата.

## Образование

Высшее  
Уральский федеральный университет имени первого Президента России Б.Н. Ельцина, Екатеринбург  
2011  
Высшая школа экономики и менеджмента, Финансы и кредит

## Повышение квалификации, курсы

Взлет Т1: из эксперта IT в лидеры команд  
2024  
Т1 Цифровая академия, Teamlead

Luxoft training  
2021  
Администрирование Jira

НПО Сапфир  
2021  
PostgreSQL dev-1

GeekBrains от Mail.ru Group  
2020  
HTML/CSS. Интерактивный курс

НОУ ДПО «Урало-Сибирский центр развития персонала «Фабрика управляющих проектами»  
2019  
Интенсивная подготовка к сертификации по международному стандарту управления проектами IPMA. Повышение квалификации

## Навыки

Русский — родной  
Английский — B2, средне-продвинутый

AI Infrastructure; AI Platform; AgentOps; Agentic Systems; External Memory; Semantic Retrieval; MCP; Self-hosted Infrastructure; Docker; Linux; Git; Markdown-first Knowledge Base; Basic Memory/MCP; OpenClaw; SQLite FTS5; Local STT; LLM Chat Ingestion; Platform Engineering; Infrastructure Transformation; DevOps; CI/CD; Kubernetes; VM Infrastructure; OpenStack; AstraLinux; Capacity Planning; Technical Program Management; Risk Management; Cross-functional Coordination; Stakeholder Management.

## Дополнительная информация

Английский B2.  
Сертификат IPMA №4460.
