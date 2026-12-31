# Youssef Ahmed

First-year Computer Science student in Cairo. I build small things that run, and I try to be able to explain every line of them.

My work so far is a set of self-contained projects: a C++ stress tester for competitive programming, a URL shortener that is actually deployed, a spam classifier written without a machine-learning library, a secret scanner, an uptime monitor, an offline practice log, an Arabic study planner that runs entirely in the browser, a C# inventory and orders API for small shops, an MVC admin dashboard for that shop, a support-ticket triage classifier that knows when to ask a human, a revenue forecaster that has to beat "same weekday last week", and a tool that reads auth logs for brute force and spray. Each of the twelve in the table below has its own test suite and runs it in CI on every push; the other repositories in the account vary, so each one states its own status in its README and STATUS.md instead of me claiming it for all of them. When something is not finished, the repository says so instead of describing a plan.

## Fields I am working through

I am studying five fields before choosing a track, on purpose and in public:

| field | what I have built in it |
| --- | --- |
| **AI / Machine Learning** | a spam classifier written from scratch: tokeniser, TF-IDF, Naive Bayes, logistic regression; a ticket triage classifier whose confidence threshold comes from out-of-fold data; a daily revenue forecaster backtested against the seasonal-naive baseline |
| **Back End** | a deployed URL shortener API with API keys and rate limiting, an ASP.NET Core inventory and orders API with JWT auth and an order state machine, and a server-rendered MVC dashboard that reports on the shop's numbers |
| **Cyber Security** | a secret scanner that runs before a push and emits SARIF; an auth-log analyser for brute force, username spray and successful logins after repeated failures |
| **DevOps** | an uptime monitor with SQLite history, Prometheus metrics and state-change alerts |
| **Mobile** | an installable offline web app that keeps a practice log on the device |

## Selected projects

| project | what it is | stack |
| --- | --- | --- |
| [**khatty (خطّتي)**](https://github.com/YoussefAxiom/study-planner) | An Arabic study planner for Egyptian university students: courses, deadlines and a daily plan built from what is actually due. Everything is stored on the device, with no server and no account. [Live](https://youssefaxiom.github.io/study-planner/) | JavaScript, localStorage, service worker |
| [**stresslab**](https://github.com/YoussefAxiom/cpp-stress-lab) | Differential stress tester: generates random cases, runs a fast solution against a brute force, and shrinks the failing input to the smallest case that still breaks it. | C++17, CMake |
| [**shortlink-api**](https://github.com/YoussefAxiom/shortlink-api) | URL shortener API with API-key writes, rate limiting keyed on the caller, expiring links and click analytics. Deployed on a free tier that sleeps when idle, so its data resets when it restarts. | FastAPI, SQLite, Docker |
| [**shopdesk-api**](https://github.com/YoussefAxiom/shopdesk-api) | Inventory and order management API for small shops: JWT auth with roles, low-stock reporting, and an order lifecycle where an illegal transition is rejected instead of quietly accepted. 24 integration tests run the real HTTP pipeline against SQLite. | C#, ASP.NET Core 8, EF Core, xUnit |
| [**shopdesk-dashboard**](https://github.com/YoussefAxiom/shopdesk-dashboard) | The admin side of that shop: revenue for the last 30 days, orders today, pending payments, low stock, a 14-day chart, products and order handling. Server-rendered Razor, cookie auth with roles, 10 integration tests. | C#, ASP.NET Core MVC, EF Core, SQLite |
| [**textguard**](https://github.com/YoussefAxiom/textguard) | Spam classifier built from the arithmetic up: TF-IDF, multinomial Naive Bayes and logistic regression, no ML library. Evaluated with 5-fold cross-validation on a real SMS corpus. | Python, standard library |
| [**ticket-triage-api**](https://github.com/YoussefAxiom/ticket-triage-api) | Routes support tickets to the right team and sends the uncertain ones to a human: TF-IDF plus logistic regression, with the confidence threshold chosen from out-of-fold data (53% of tickets auto-routed at 94% accuracy). 18 tests, including model-quality gates. | FastAPI, scikit-learn, pytest, Docker |
| [**sales-insight**](https://github.com/YoussefAxiom/sales-insight) | Daily revenue forecasting on a real retail dataset (541,909 invoice lines): lag and calendar features, three models, one-day-ahead backtest on an untouched 28-day window, and a self-contained report. Gradient boosting beats the naive baseline by 11% on MAE. [Live report](https://youssefaxiom.github.io/sales-insight/) | Python, pandas, scikit-learn, matplotlib |
| [**leakcheck**](https://github.com/YoussefAxiom/leakcheck) | Scans a working tree or the staged diff for credentials, redacts the findings, and prints SARIF for code scanning. Ten documented rules with a stated severity each. | Python, standard library |
| [**authwatch**](https://github.com/YoussefAxiom/authwatch) | Reads sshd and sudo logs and reports four things: brute force, username spray, successful logins after repeated failures, and scanning for accounts that do not exist. Standard library only, JSON report and a CI-gateable exit code. 21 tests. | Python, standard library |
| [**healthwatch**](https://github.com/YoussefAxiom/healthwatch) | Probes HTTP endpoints on an interval, records every result in SQLite, exposes Prometheus metrics, and alerts once per state change instead of once per failure. | Python, SQLite, Docker |
| [**pocket-log**](https://github.com/YoussefAxiom/pocket-log) | A practice log that runs entirely on the phone: no account, no server, no network after the first load. | JavaScript, IndexedDB, service worker |

Also worth a look: [**cfcoach**](https://github.com/YoussefAxiom/codeforces-coach) turns a Codeforces profile into a practice plan, [**selenium-qa-suite**](https://github.com/YoussefAxiom/selenium-qa-suite) is a Java/TestNG suite that runs against a real site with the run report committed, and [**cs-course-projects**](https://github.com/YoussefAxiom/cs-course-projects) holds thirteen small course projects, each with its own tests and CI.

## Certificates and badges

| credential | issuer | link |
| --- | --- | --- |
| SQL (Basic) Certificate | HackerRank | [verify](https://www.hackerrank.com/certificates/03f67c698eb8) |
| Python (Basic) Certificate | HackerRank | [verify](https://www.hackerrank.com/certificates/e6447a6cb055) |
| Introduction to Generative AI - Training Badge | AWS Educate (Credly) | [verify](https://www.credly.com/badges/e74a0e43-d5b0-443f-b81b-4be46c0e4282) |
| LFS162: Introduction to DevOps and Site Reliability Engineering | The Linux Foundation | [verify](https://www.credly.com/badges/916b9ad0-f69f-4e9d-8901-caab2377c9a1) |
| ISTQB Foundation Level | MaharaTech (ITIDA) | [verify](https://maharatech.gov.eg/mod/customcert/verify_certificate.php?code=mOovSwqkX6) |
| Introduction to Software Testing Concepts & Techniques | MaharaTech (ITIDA) | [verify](https://maharatech.gov.eg/mod/customcert/verify_certificate.php?code=jiIWdcwGDd) |
| Kaggle Learn: Python | Kaggle | [verify](https://www.kaggle.com/learn/certification/youssefahmed8908/python) |
| Kaggle Learn: Intro to Machine Learning | Kaggle | [verify](https://www.kaggle.com/learn/certification/youssefahmed8908/intro-to-machine-learning) |
| Kaggle Learn: Intermediate Machine Learning | Kaggle | [verify](https://www.kaggle.com/learn/certification/youssefahmed8908/intermediate-machine-learning) |

## Languages and tools

`C++17` · `C#` · `.NET 8` · `ASP.NET Core` · `EF Core` · `Python` · `SQL` · `JavaScript` · `Java` · `FastAPI` · `SQLite` · `pandas` · `scikit-learn` · `Selenium` · `TestNG` · `Docker` · `JWT` · `xUnit` · `pytest` · `Git` · `Linux` · `GitHub Actions` · `Prometheus`

## Currently

- Working through data structures and algorithms, one topic at a time, and solving on [LeetCode](https://leetcode.com/u/YoussefAxiom/) and [Codeforces](https://codeforces.com/profile/Youssef_CS)
- Learning backend and DevOps by running services, not by reading about them
- Keeping every course and badge I finish attached to something that runs

## Find me

[LinkedIn](https://www.linkedin.com/in/youssefahmedhamdy/) · [Codeforces](https://codeforces.com/profile/Youssef_CS) · [LeetCode](https://leetcode.com/u/YoussefAxiom/) · [Kaggle](https://www.kaggle.com/youssefahmed8908)
