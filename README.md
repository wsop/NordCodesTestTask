# NordCodes API — Тестовое задание

**Дата прогона:** 2026-05-03  
**Тестируемый сервис:** https://apitests.nyc.wf  
**Охват:** POST /authorization, POST /transaction, GET|POST /logout

---

## Состав пакета

| Файл | Содержимое |
|------|-----------|
| `Test_Cases_NordCodes.xlsx` | 52 тест-кейса (3 листа: Чек-лист, Тест-кейсы, Матрица покрытия) |
| `NordCodes_API.postman_collection.json` | Postman Collection v2.1 — 32 запроса, 96 ассертов |
| `NordCodes_API.postman_environment.json` | Окружение Postman (переменные baseUrl, token и др.) |
| `Bug_Reports_NordCodes.xlsx` | 9 баг-репортов с curl-командами для воспроизведения |

---

## Запуск коллекции

**Через Postman Desktop:**
1. File → Import → выбрать `NordCodes_API.postman_collection.json`
2. File → Import → выбрать `NordCodes_API.postman_environment.json`
3. Активировать окружение «NordCodes — Test»
4. Запустить папку или всю коллекцию через Collection Runner

**Через Newman (CLI):**
```
newman run NordCodes_API.postman_collection.json -e NordCodes_API.postman_environment.json
```

Порядок запросов в папке `04. E2E` критичен — не менять вручную.

---

## Краткая сводка

- Тест-кейсов: 52 (Pass: 37, Fail: 10, Blocked: 5)
- Дефектов: 9 (Critical P1: 2, Major P2–P3: 4, Minor P3–P4: 3)
- Наиболее критичный: BUG-001 — отрицательный `amount` в транзакции увеличивает баланс

---

## Допущения

- Нагрузочное и backend-тестирование (БД, логи) в настоящее задание не входят.
- Кейсы TC-050, TC-051 (sliding TTL 15 минут) помечены Blocked — для выполнения требуются временны́е паузы и отдельный ручной прогон.
- Баланс аккаунта `admin` персистируется между сессиями; начальные значения в тест-кейсах указаны на момент прогона.
