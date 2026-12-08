# Управление качеством MopsStore

[![Quality Gate](https://github.com/keril1101/mopsstore-quality-labs/actions/workflows/quality-gate.yml/badge.svg)](https://github.com/keril1101/mopsstore-quality-labs/actions/workflows/quality-gate.yml)

[Исходный код и инструкции](quality-source.zip) содержат четыре учебных стенда. GitHub Actions распаковывает тот же архив и запускает проверку. Для локального запуска распакуйте архив: внутри каждой папки есть README.

1. **lab1** — ESLint, Prettier, Vitest и контроль покрытия.
2. **lab2** — Playwright, E2E в четырёх профилях, трассы и визуальная регрессия.
3. **lab3** — Lighthouse CI и бюджет производительности.
4. **lab4** — k6: основной тест, сравнение задержек, stress и soak.
5. **ci** — сводный барьер качества и сборка технических отчётов.

Отчёты успешных прогонов основной ветки публикуются на [GitHub Pages](https://keril1101.github.io/mopsstore-quality-labs/). Проверки запускаются при push, pull request, вручную и по расписанию в 06:00 UTC. Codecov и SMTP не активируются без настройки секретов.
