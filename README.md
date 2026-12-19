<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0f2027,50:203a43,100:2c5364&amp;height=170&amp;section=header&amp;text=%D0%90%D0%BB%D0%B5%D0%BA%D1%81%D0%B5%D0%B9%20%D0%95%D1%84%D0%B8%D0%BC%D0%BE%D0%B2&amp;fontSize=42&amp;fontColor=ffffff&amp;fontAlignY=38&amp;desc=Data%20Analyst%20%2F%20Data%20Engineer&amp;descAlignY=60&amp;descSize=16" width="100%" alt="Алексей Ефимов · Data Analyst / Data Engineer" />
</p>

<h1 align="center">Привет, я Алексей 👋</h1>
<h3 align="center">Ищу стажировку в аналитике данных или Data Engineering</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=18&amp;pause=1000&amp;color=58A6FF&amp;center=true&amp;vCenter=true&amp;width=560&amp;lines=SQL+%7C+Product+metrics;A%2FB+tests+%7C+DataLens;ETL+%7C+PostgreSQL+%7C+Docker" alt="SQL · A/B-тесты · DataLens · ETL · PostgreSQL · Docker" />
</p>

<p align="center">
  <a href="https://t.me/EfimovAN18"><img src="https://img.shields.io/badge/Telegram-@EfimovAN18-26A5E4?style=flat-square&amp;logo=telegram&amp;logoColor=white" alt="Telegram" /></a>
  <a href="mailto:a_efimov06@mail.ru"><img src="https://img.shields.io/badge/Email-%D0%9D%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C-005FF9?style=flat-square&amp;logo=maildotru&amp;logoColor=white" alt="Написать на почту" /></a>
</p>

## 💫 Обо мне

- 🎓 Живу в Москве, учусь в **Московском Политехе** на направлении «Разработка и интеграция бизнес-приложений».
- 📊 В аналитике мне нравится разбираться, почему меняются метрики. Например, в A/B-тесте оплаты я проверил, как распределялся трафик и в какой день разошлись результаты групп.
- 🔧 В проектах по **Data Engineering** пишу загрузчики на Python и Java. Проверяю, что произойдёт при повторном запуске, отмене заказа или ошибке в данных.
- 🏦 На хакатоне **«Альфа-Будущее»** работал над данными и сервисом на .NET для [LoanAI](https://github.com/Mihagan12pro/LoanAI).
- 🎵 Для души собрал [плеер на Arduino](https://github.com/EfimovAN18/arduino-cat-jukebox), где кот на экране танцует в такт музыке.

## 🏆 Лучшие проекты

| Проект | Что сделал и что выяснил |
| --- | --- |
| **[A/B-тест оплаты](https://github.com/EfimovAN18/ab-payment-funnel-test)** | Проверил эксперимент на 3 066 участниках. Конверсия составила **29,5% в A и 18,4% в B**. Из-за перекоса в распределении трафика (SRM) пока рано связывать разницу с новой воронкой. [Расчёты](https://github.com/EfimovAN18/ab-payment-funnel-test/blob/main/notebooks/ab_test_analysis.ipynb) |
| **[Orders Data Lab](https://github.com/EfimovAN18/orders-data-lab)** | Настроил ETL из базы приложения на FastAPI в SQLite и собрал SQL-отчёт о продажах. Из **600** синтетических заказов в [демо](https://github.com/EfimovAN18/orders-data-lab/blob/main/docs/demo-report/metrics.json) оплачены **477**. Если данные не проходят проверку, в хранилище остаётся предыдущий снимок. |
| **[Checkout Funnel](https://github.com/EfimovAN18/checkout-funnel)** | Сравнил 12 000 синтетических сессий. Самый большой разрыв в конверсии обнаружил на шаге «корзина → оформление» — **76,15%** на компьютере и **59,21%** на телефоне. [SQL](https://github.com/EfimovAN18/checkout-funnel/blob/main/sql/funnel.sql) |
| **[Orders Warehouse](https://github.com/EfimovAN18/orders-warehouse)** | Написал [загрузчик](https://github.com/EfimovAN18/orders-warehouse/blob/main/warehouse.py), который обновляет заказ только при увеличении номера версии. Повторная загрузка двух файлов в демо даёт **0 изменений**. При отмене заказа витрина пересчитывает выручку за исходную дату. |
| **[Яндекс Афиша](https://github.com/EfimovAN18/yandex-afisha-analytics)** | В выборке за 2024 год число заказов выросло **с 34,2 тыс. в июне до 99,3 тыс. в октябре**. Собрал [дашборд в DataLens](https://datalens.yandex/so3p8ie2vmy6b/) с разбивкой по регионам и событиям. |
| **[Курсы валют ЦБ РФ](https://github.com/EfimovAN18/cbr-rates-collector)** | Разработал сервис на Java, который ежедневно загружает курсы из XML в PostgreSQL, догружает историю и отдаёт статистику через REST API. [Запись за день](https://github.com/EfimovAN18/cbr-rates-collector/tree/main/src/main/java/ru/efimov/rates/load) проходит в одной транзакции. |
| **[Прогноз оттока](https://github.com/EfimovAN18/telco-churn-prediction)** | Сравнил три модели на данных оператора связи. На тестовой выборке ROC-AUC у логистической регрессии **0,841**, у бустинга и нейросети **0,844**. [Сравнение моделей](https://github.com/EfimovAN18/telco-churn-prediction/blob/main/notebooks/churn_analysis.ipynb) |

## 💻 Стек

### 📊 Анализ данных и статистика

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![DataLens](https://img.shields.io/badge/DataLens-D43C22?style=for-the-badge)

A/B-тесты · доверительные интервалы · бутстреп · воронки · когортный анализ

### 🔧 Data Engineering

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A02C2C?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

CTE и оконные функции · витрины · полные и инкрементальные загрузки · транзакции · проверки качества данных

### 🧠 Машинное обучение

![scikit-learn](https://img.shields.io/badge/scikit--learn-17557E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-D7472A?style=for-the-badge&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-503CCC?style=for-the-badge&logo=ultralytics&logoColor=white)

### ⚙️ Разработка и тестирование

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-236188?style=for-the-badge&logo=pytest&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)

## 🚀 Все проекты

### 📊 Аналитика и проверка гипотез

| Проект | Что исследовал |
| --- | --- |
| [Длительность госпитализации](https://github.com/EfimovAN18/hospital-stay-analysis) | На 120 846 госпитализациях сравнил плановые и экстренные случаи. Разница средних составила **3,47 дня**, без отделения суточного наблюдения — **0,68 дня**. [Ноутбук](https://github.com/EfimovAN18/hospital-stay-analysis/blob/main/notebooks/hospital_analysis.ipynb) |
| [Платёжная воронка](https://github.com/EfimovAN18/ab-payment-funnel-test) | Проверил распределение участников по группам, оценил разницу конверсий и построил доверительные интервалы для выручки на участника. |
| [Яндекс Афиша](https://github.com/EfimovAN18/yandex-afisha-analytics) | Сравнил частоту покупок с разных устройств и сезонную динамику спроса. |
| [Туризм в регионах РФ](https://github.com/EfimovAN18/russia-tourism-analysis) | Исследовал рынок турпакетов и средств размещения по данным Росстата за 2018–2023 годы. |
| [Рекомендательный алгоритм](https://github.com/EfimovAN18/recommendation-ab-test-analysis) | Рассчитал размер выборки и сравнил долю первых сессий, в которых пользователь просмотрел хотя бы четыре страницы. |
| [Продуктовые метрики и A/B-тест](https://github.com/EfimovAN18/sql-metrics-and-ab-testing) | Рассчитал активность пользователей Яндекс Книг и проанализировал эксперимент с новым интерфейсом. |
| [GoFast](https://github.com/EfimovAN18/gofast-business-hypotheses) | Сравнил поездки и выручку от пользователей с подпиской и без неё. |
| [ДТП в двух регионах](https://github.com/EfimovAN18/road-accidents-analysis) | Проверил качество данных о ДТП в Кировской и Московской областях, изучил динамику аварий. |
| [Рынок видеоигр](https://github.com/EfimovAN18/game-industry-preprocessing) | Подготовил к анализу данные об играх за 2000–2013 годы. |

### 🗄️ SQL и продуктовые метрики

| Проект | Что посчитал |
| --- | --- |
| [Checkout Funnel](https://github.com/EfimovAN18/checkout-funnel) | Построил воронку с учётом порядка событий внутри сессии. [Конверсии по устройствам](https://github.com/EfimovAN18/checkout-funnel/blob/main/funnel.csv) |
| [Благотворители фонда «АиФ. Доброе сердце»](https://github.com/EfimovAN18/aif-donors-cohort-analysis) | Рассчитал MAU, [удержание когорты](https://github.com/EfimovAN18/aif-donors-cohort-analysis/blob/main/sql/02_retention_by_sex.sql), средний чек и LTV за период наблюдения. Сгруппировал позиции по заказам, чтобы избежать двойного учёта пожертвований. |
| [Вакансии аналитиков на hh.ru](https://github.com/EfimovAN18/hhru-analyst-job-market-analysis) | Сравнил требования к аналитикам данных и системным аналитикам по вакансиям за май и июнь 2024 года. |
| [DonorSearch](https://github.com/EfimovAN18/donorsearch-data-analysis) | Оценил активность доноров, использование бонусов и планирование донаций. |
| [Секреты Тёмнолесья](https://github.com/EfimovAN18/darkwood-secrets-sql-analysis) | Исследовал долю платящих игроков и внутриигровые покупки. |
| [Недвижимость Петербурга и Ленобласти](https://github.com/EfimovAN18/real-estate-market-analysis) | Изучил сезонность и сроки публикации объявлений о продаже жилья. |

### 🔧 Data Engineering

| Проект | Как устроена загрузка | Стек |
| --- | --- | --- |
| [Orders Data Lab](https://github.com/EfimovAN18/orders-data-lab) | [Полный снимок](https://github.com/EfimovAN18/orders-data-lab/tree/main/orders_lab/pipeline) → JSONL → проверки качества → обновление таблиц фактов и измерений в SQLite. [Тесты ETL](https://github.com/EfimovAN18/orders-data-lab/blob/main/tests/test_pipeline.py) | Python, FastAPI, SQLAlchemy, PostgreSQL, pytest |
| [Orders Warehouse](https://github.com/EfimovAN18/orders-warehouse) | Инкрементальная загрузка CSV по полю `revision`. При ошибке откатывается весь файл. [Схема и витрина продаж](https://github.com/EfimovAN18/orders-warehouse/blob/main/schema.sql) | Python, SQLite |
| [Курсы валют ЦБ РФ](https://github.com/EfimovAN18/cbr-rates-collector) | Загружаю курсы по расписанию. Уникальный ключ по валюте и дате защищает от дублей. [Тест API](https://github.com/EfimovAN18/cbr-rates-collector/blob/main/src/test/java/ru/efimov/rates/web/RatesApiIntegrationTest.java) | Java 21, Spring Boot, PostgreSQL, Flyway |

### 🧠 Машинное обучение

| Проект | Задача | Стек |
| --- | --- | --- |
| [Отток клиентов](https://github.com/EfimovAN18/telco-churn-prediction) | Прогноз ухода абонентов и выбор порога для предложения скидки с учётом её стоимости | pandas, scikit-learn, PyTorch |
| [MGTS Object ImageReviewer](https://github.com/EfimovAN18/MGTS_Object_ImageReviewer) | [Поиск объектов](https://github.com/EfimovAN18/MGTS_Object_ImageReviewer/blob/main/src/inspector.py) на фото и видео. Модель определяет состояние люков, для опор пока доступно только обнаружение | YOLO11, FastAPI, ASP.NET Core |

### 🏦 Хакатоны

**[LoanAI](https://github.com/Mihagan12pro/LoanAI) · «Альфа-Будущее»** — командный проект кредитного кабинета для малого бизнеса.

Я написал генератор синтетических данных на Python, подготовил SQL-витрины в PostgreSQL для дашборда в Metabase, разработал сервис People на .NET и подключил JWT-авторизацию для кредитного помощника.

### ⚙️ Разработка и электроника

| Проект | Что внутри | Стек |
| --- | --- | --- |
| [URL Shortener](https://github.com/EfimovAN18/url-shortener) | Короткие ссылки со сроком действия, статистика переходов и кэширование | Java, Spring Boot, PostgreSQL |
| [Arduino Cat Jukebox](https://github.com/EfimovAN18/arduino-cat-jukebox) | Джойстик переключает треки, Python определяет ритм, Arduino управляет анимацией на дисплее | Arduino, Python, librosa |
| [Менеджер задач](https://github.com/EfimovAN18/cpp-task-manager) | Приоритеты, дедлайны, поиск и сохранение задач | C++17, CMake, CTest |
| [Калькулятор](https://github.com/EfimovAN18/cpp-calculator) | Разбор выражений, история вычислений и автоматические тесты | C++, CMake |
| [Учебный центр](https://github.com/EfimovAN18/Education-center) | Командный проект системы управления учебным центром | C#, .NET |

## 📈 GitHub-статистика

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=EfimovAN18&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;include_all_commits=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=EfimovAN18&amp;layout=compact&amp;langs_count=8&amp;theme=tokyonight&amp;hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=EfimovAN18&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=EfimovAN18&amp;theme=tokyo-night&amp;hide_border=true&amp;area=true" alt="График активности на GitHub" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:2c5364,50:203a43,100:0f2027&amp;height=110&amp;section=footer" width="100%" alt="" />
</p>
