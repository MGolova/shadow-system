# Команда Shadow System

Shadow System — русскоязычное приложение в `index.html`. Сохраняйте текущий дизайн, вкладки, поведение XP, ключ `shadow-v1` и совместимость с прежними записями журнала. Проверяйте сценарии на вымышленных данных.

## Роли

| Агент | Область работы |
| --- | --- |
| `architect` | Структура приложения, совместимость данных, оценка компромиссов |
| `frontend-developer` | Интерфейс, обработчики и состояние |
| `ui-ux-designer` | Взаимодействия, мобильная вёрстка и доступность |
| `animation-developer` | SVG, фазы упражнений и управление демонстрациями |
| `qa-tester` | Приёмка, регрессии и подтверждение проверок |
| `security-specialist` | Защитный обзор кода и приватность данных |
| `fitness-researcher` | Источники по упражнениям и проверка визуальных подсказок |
| `github-specialist` | Ветки, дифф, публикация и проверка статуса PR |

## Взаимодействие

1. Координатор выбирает нужные роли и передаёт цель, допустимые файлы, критерии приёмки и базовую ревизию. Делегирование остаётся в пределах разрешений текущей сессии.
2. Независимые обзоры можно запускать параллельно. Поскольку приложение собрано в одном HTML-файле, назначайте одного редактора `index.html` за раз или последовательно применяйте правки из отдельных рабочих деревьев. Обзор и исследование возвращают рекомендации координатору.
3. Для изменения упражнения передайте заключение исследователя специалисту по анимации. Для изменений интерфейса согласуйте взаимодействия с дизайнером. Перед публикацией координатор собирает релевантные проверки QA и защитного обзора.
4. Каждый агент сообщает проверенный объём, изменённые файлы или находки, выполненные проверки и пробелы. Координатор проверяет итоговый дифф, разрешает противоречия и формирует описание PR.
5. Работайте в тематических ветках от актуальной базы. `main` используйте как базу PR. Сохраняйте чужие рабочие изменения и отдельную историю анимаций.

## Данные и настройки

Используйте синтетические записи и обезличенные описания. Держите реальные записи о здоровье, журнал, экспорты и секреты вне сообщений агентам, внешних запросов, логов и PR. Работайте с существующими разрешениями и инструментами. Сторонние установочные скрипты, изменения настроек безопасности и публикация за пределами порученного PR исключены.

## Источники и совместимость

Определения в `.codex/agents/` используют поля `name`, `description` и `developer_instructions`. Модель и разрешения наследуются от сессии. Ограничения ролей в инструкциях описывают рабочий процесс. [Документация Codex](https://developers.openai.com/codex/subagents)

Роли адаптированы по семи шаблонам VoltAgent. Названия исходников приведены для повторного обзора.

| Роль | Исходный шаблон |
| --- | --- |
| Архитектор | [architect-reviewer](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/04-quality-security/architect-reviewer.toml) |
| Frontend | [frontend-developer](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/01-core-development/frontend-developer.toml) |
| UI/UX | [ui-designer](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/01-core-development/ui-designer.toml) |
| Анимация | Собственное определение для демонстраций Shadow System |
| QA | [qa-expert](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/04-quality-security/qa-expert.toml) |
| Безопасность | [security-auditor](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/04-quality-security/security-auditor.toml) |
| Фитнес | [scientific-literature-researcher](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/10-research-analysis/scientific-literature-researcher.toml) |
| GitHub | [git-workflow-manager](https://github.com/VoltAgent/awesome-codex-subagents/blob/main/categories/06-developer-experience/git-workflow-manager.toml) |
