# AI-assisted Development Workflow

![AI Development Architecture](diagrams/02-ai-development-architecture.png)

[SVG](diagrams/02-ai-development-architecture.svg)

## Роли

| Роль | Функции |
|---|---|
| Owner | Продукт, приоритеты, архитектурные решения, существенные разрешения |
| ChatGPT / Coordinator | Backlog, scope, критерии, handoff, оценка результатов и приёмка |
| Codex / CODER | Реализация и применимые тесты в согласованных границах |
| Independent REVIEWER | Проверка конкретного кандидата в отдельной сессии, без исправления |
| Cezar | Пилотная оркестрация разрешённых LOW-risk синтетических задач |
| GitHub / CI | Контроль версий, PR и проверок |

Вспомогательные специализации подключаются по необходимости, а не представляют постоянно работающий автономный коллектив. Часть переходов между инструментами остаётся ручной.

## Управление контекстом

Система v4/D-02 разделяет инструкции агентов, назначение проекта, требования, архитектуру, контракты, решения, статус, backlog, handoff и workflow. Актуальные документы подбираются по задаче вместо загрузки всей истории. Передача работы фиксирует baseline, scope, принятые решения, доказательства, ограничения и следующий разрешённый шаг.

## Жизненный цикл задачи

![Controlled Development Lifecycle](diagrams/03-controlled-development-lifecycle.png)

[SVG](diagrams/03-controlled-development-lifecycle.svg)

| Риск | Применяемые проверки |
|---|---|
| LOW | CODER, применимые тесты, ревью при требовании координатора, ACCEPT |
| MEDIUM | Тесты и обязательное независимое ревью до приёмки |
| HIGH | Критические доказательства, независимое ревью, human security review по применимости |

При REJECT — адресная коррекция и повторное независимое ревью, когда оно обязательно. PLATFORM_BLOCKED останавливает затронутую работу. ACCEPT, CI, merge, deployment и runtime verification — разные контрольные точки; разрешение одной не означает разрешение остальных.

## Cezar: ограниченный пилот

![Workflow](screenshots/01-cezar-workflow.png)

Шаблон `autodca-low-risk` включает CODER, проверку diff, отдельный advisory REVIEWER, максимум одну корректирующую итерацию, human gate и STOP. В синтетическом AUTO-WF-01 подтверждены выполнение, предварительное ревью и согласование владельца. Два отдельных симуляционных сценария проверили исправление и остановку после исчерпания коррекции.

[Человеческое согласование — конфигурация gate](screenshots/03-human-approval-gate.png) · [Список задач](screenshots/04-task-list.png)

Advisory review не заменяет обязательного независимого ревью. Полный реальный corrective loop и техническая read-only изоляция REVIEWER нового workflow не доказаны; Cezar Manager заблокирован по совместимости. Пилот не разрешает публикацию, merge, deployment или финансовые операции.

## Примеры артефактов

[Портфельный обзор правил агентов](AGENT_POLICY.md) · [Шаблон задачи](../.github/ISSUE_TEMPLATE/agent-task.yml) · [Шаблон PR](../.github/pull_request_template.md) · [Сохранённый пример CI](examples/ci.yml).
