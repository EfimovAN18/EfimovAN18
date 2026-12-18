# Алексей Ефимов

**Data Analyst / Data Engineer — ищу стажировку**  
Python · SQL · PostgreSQL · Аналитика данных · ETL

Москва · студент Московского Политеха, направление «Разработка и интеграция бизнес-приложений».

В учебных и личных проектах очищаю данные, рассчитываю продуктовые метрики, проверяю статистические гипотезы и разрабатываю загрузки данных. Уделяю внимание корректности экспериментов, уровню агрегации, повторным запускам ETL и проверкам качества.

[Telegram: @EfimovAN18](https://t.me/EfimovAN18) · [Email: a_efimov06@mail.ru](mailto:a_efimov06@mail.ru)

## Избранные проекты

### [A/B-тест платёжной воронки](https://github.com/EfimovAN18/ab-payment-funnel-test) · Data Analyst

Проверил корректность эксперимента на учебной выборке из **3 066 участников**: сроки, пересечения групп и распределение трафика. Рассчитал конверсию, выручку на участника и доверительные интервалы.

- Конверсия в выборке: **29,5% в A и 18,4% в B**, разность B − A — **−11,1 п. п.**
- Обнаружил несоответствие размеров групп плановому распределению 50/50 — **SRM, p = 0,019**.
- Выделил расхождение метрик у пользователей, пришедших с 6 июня. Причинный вывод требует проверки распределения трафика и логирования; технический сбой остаётся гипотезой.

**Стек:** Python, pandas, NumPy, SciPy, Matplotlib.  
[Ноутбук с расчётами и результатами](https://github.com/EfimovAN18/ab-payment-funnel-test/blob/main/notebooks/ab_test_analysis.ipynb)

### [Длительность госпитализации](https://github.com/EfimovAN18/hospital-stay-analysis) · Data Analyst

Исследовал **120 846 госпитализаций** после удаления **4 415 полных дубликатов**. Провёл EDA, проверку гипотез и сравнение групп с учётом состава отделений.

- Разница средних между плановыми и экстренными госпитализациями — **3,47 дня**; после исключения отделения суточного наблюдения — **0,68 дня**.
- Показал, насколько итоговое сравнение зависит от состава выборки. Дополнял p-value размером различия и доверительным интервалом.

**Стек:** Python, pandas, NumPy, SciPy, Matplotlib.  
[Ноутбук с сохранёнными результатами](https://github.com/EfimovAN18/hospital-stay-analysis/blob/main/notebooks/hospital_analysis.ipynb) · Для повторного расчёта нужен исходный CSV из материалов курса.

### [Orders Data Lab](https://github.com/EfimovAN18/orders-data-lab) · Data Engineer

Собрал полный путь данных: **FastAPI → база приложения PostgreSQL / SQLite → ETL → аналитическое хранилище SQLite → SQL-отчёт**. Демонстрационные данные синтетические.

- Реализовал согласованный полный снимок, сохранение JSONL, проверки ключей, статусов и денежных сумм, атомарное обновление измерений и фактов, журнал запусков.
- Подготовил SQL-расчёты выручки, среднего чека и повторных покупок, выгрузки CSV и HTML-отчёт. В сохранённом демо — **600 заказов, из них 477 оплаченных**.
- В тестах предусмотрены повторный запуск, отмена заказа и сохранение последнего корректного снимка при ошибке. CI настроен для проверок с SQLite и PostgreSQL.

**Стек:** Python, SQL, FastAPI, SQLAlchemy, PostgreSQL, SQLite, pytest, Docker Compose, GitHub Actions.  
[ETL](https://github.com/EfimovAN18/orders-data-lab/tree/main/orders_lab/pipeline) · [Демо-метрики](https://github.com/EfimovAN18/orders-data-lab/blob/main/docs/demo-report/metrics.json) · [Тесты ETL](https://github.com/EfimovAN18/orders-data-lab/blob/main/tests/test_pipeline.py)

### [Сборщик курсов ЦБ РФ](https://github.com/EfimovAN18/cbr-rates-collector) · Data Engineer

Разработал сервис загрузки курсов из XML API ЦБ РФ в PostgreSQL с аналитикой через REST API.

- Реализовал загрузку по расписанию и догрузку истории, транзакционную запись курсов и защиту от повторной вставки по паре «валюта — дата».
- Добавил журнал загрузок со статусами `SUCCESS`, `SKIPPED`, `FAILED`, миграции Flyway и API для динамики, статистики и конвертации валют.
- Подготовил тесты парсера и расчётов, интеграционный тест API с подменой источника данных и workflow сборки в GitHub Actions.

**Стек:** Java 21, Spring Boot, PostgreSQL, Flyway, JUnit, Docker Compose.  
[Загрузка и расписание](https://github.com/EfimovAN18/cbr-rates-collector/tree/main/src/main/java/ru/efimov/rates/load) · [Интеграционный тест](https://github.com/EfimovAN18/cbr-rates-collector/blob/main/src/test/java/ru/efimov/rates/web/RatesApiIntegrationTest.java)

## Практические примеры SQL и ETL

### [Checkout Funnel](https://github.com/EfimovAN18/checkout-funnel) — последовательная SQL-воронка

Построил воронку «просмотр → корзина → оформление → покупка» на **12 000 синтетических сессий**. SQL учитывает строгий порядок событий внутри сессии и рассчитывает конверсии отдельно для desktop и mobile.

- Наибольший разрыв — **16,94 п. п.** на переходе «корзина → оформление»: **76,15% для desktop против 59,21% для mobile**.
- Подготовил генератор с фиксированным seed и выгрузку метрик в CSV. Различия заложены в сценарий генерации; результат демонстрирует метод анализа.

**Стек:** Python, SQL, SQLite.  
[SQL-запрос](https://github.com/EfimovAN18/checkout-funnel/blob/main/sql/funnel.sql) · [Результаты](https://github.com/EfimovAN18/checkout-funnel/blob/main/funnel.csv)

### [Orders Warehouse](https://github.com/EfimovAN18/orders-warehouse) — инкрементальная загрузка заказов

Реализовал локальный ETL **CSV → SQLite → SQL-витрина** на синтетических данных. Новая версия заказа применяется только при увеличении `revision`.

- Повторная загрузка двух демонстрационных пакетов даёт **0 изменений** и не создаёт дубликатов.
- Добавил валидацию и отдельную транзакцию на каждый CSV: ошибка откатывает изменения этого файла.
- Витрина считает выручку по актуальным статусам: отмена заказа исключает его сумму из выручки за исходную дату. Деньги хранятся целыми сотыми долями валюты.

**Стек:** Python, SQL, SQLite.  
[Загрузчик](https://github.com/EfimovAN18/orders-warehouse/blob/main/warehouse.py) · [Схема и витрина](https://github.com/EfimovAN18/orders-warehouse/blob/main/schema.sql)

## Ещё по аналитике

- **[Яндекс Афиша](https://github.com/EfimovAN18/yandex-afisha-analytics)** — SQL-датасет, исследование спроса в Python и [дашборд в DataLens](https://datalens.yandex/so3p8ie2vmy6b/) с выручкой, заказами и сегментами.
- **[Когортный анализ благотворителей](https://github.com/EfimovAN18/aif-donors-cohort-analysis)** — SQL-запросы для MAU, retention, среднего чека и LTV за наблюдаемый период. Использовал CTE и оконные функции, агрегировал суммы на уровне заказа для исключения повторного учёта.

## Навыки, применённые в проектах

| Область | Инструменты и задачи |
| --- | --- |
| SQL | PostgreSQL, SQLite, JOIN, CTE, оконные функции, агрегации, витрины |
| Аналитика | Python, pandas, NumPy, SciPy, Matplotlib, Jupyter, DataLens; EDA, воронки, когортный анализ, A/B-тесты, SRM, доверительные интервалы, бутстреп |
| Data Engineering | ETL, полные снимки и инкрементальные обновления, идемпотентность, транзакции, проверки качества, JSONL / CSV, журналирование |
| Разработка и проверка | Git, Docker Compose, GitHub Actions, pytest; FastAPI / SQLAlchemy, Java / Spring Boot, Flyway, JUnit |
