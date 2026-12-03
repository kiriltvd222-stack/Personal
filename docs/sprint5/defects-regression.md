# Звіт про регресійний дефект та верифікацію дефектів модуля v2.0.0

## 1. Новий регресійний дефект (регресія v2)

### [BUG-011] Регресія v2: LeaveCalculator.canRequest() повертає false при граничному значенні тривалості відпустки (duration == balance)

* **ID дефекту:** `BUG-011` (GitHub Issue `#12`)
* **Тип дефекту:** Регресія v2 (`Passed` у `v1.0.0` → `Failed` у `v2.0.0`)
* **Джерело виявлення:** Автотест `ua.kpi.tzyapz.personal.LeaveCalculatorTest#canRequestBoundaryChecks`
* **Пов'язана вимога:** `BL-40` (Умова подання заявки на відпустку: заявка дозволена, якщо запитувана тривалість не перевищує доступний баланс `duration <= balance`)
* **Серйозність (Severity):** `Major`
* **Пріоритет (Priority):** `P2`
* **Статус:** `New` / `Open` (`sprint:5`)
* **Виконавець та дата виявлення:** Ходячих Нікіта, 03.12.2026

**Передумови:**
* Зібрано та підключено модуль бізнес-логіки `personal-module` версії `2.0.0` (`ua.kpi.tzyapz.personal.LeaveCalculator`).
* У попередній версії `v1.0.0` тест `LeaveCalculatorTest#canRequestBoundaryChecks` виконувався успішно (`Passed`).

**Кроки відтворення:**
1. Викликати метод `LeaveCalculator.canRequest(requestedDays, availableBalance)` для граничного випадку, коли запитувана кількість днів відпустки дорівнює доступному балансу (`requestedDays == availableBalance`, наприклад `5` днів при балансі `5` днів).
2. Порівняти повернуте логічне значення з очікуваним згідно зі специфікацією `BL-40`.
3. Альтернативно: виконати `mvn test -Dtest=LeaveCalculatorTest#canRequestBoundaryChecks` на модулі `v2.0.0`.

**Фактичний результат (v2.0.0):**
* Метод `canRequest()` повертає `false` (заявка на відпустку відхиляється, ніби балансу недостатньо).
* Вивід JUnit 5: `org.opentest4j.AssertionFailedError: expected: <true> but was: <false>`.

**Очікуваний результат:**
* Метод `canRequest()` має повертати `true`, оскільки умова `duration <= balance` виконується на межі діапазону.

**Причина регресії:**
* Під час виправлення дефектів підрахунку робочих днів у `LeaveCalculator` (`v2.0.0`) розробники помилково замінили нестроге порівняння `<=` на суворе `<` у методі `canRequest()`.

---

## 2. Повторно відкриті дефекти модуля (статус `Reopened` на v2.0.0)

| ID дефекту | Issue | Вимога | Автотест | Результат на v1 | Результат на v2 | Коментар верифікації (03.12.2026 · Ходячих Нікіта) |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| **BUG-008** | `#9` | `BL-60` | `ua.kpi.tzyapz.personal.PayrollCalculatorTest#hourlyRateCalculatesCorrectly(String, String)[3]` | `Failed` | `Failed` | Заявлене виправлення не підтвердилось: метод досі використовує `RoundingMode.DOWN` замість `HALF_UP`, повертає `119.04` замість `119.05`. Статус змінено на `Reopened`. |
| **BUG-010** | `#11` | `BL-80` | `ua.kpi.tzyapz.personal.EmployeeValidatorTest#isOldEnoughReturnsFalseOneDayBeforeSixteen` | `Failed` | `Failed` | Заявлене виправлення не підтвердилось: `isOldEnough()` порівнює лише роки народження без урахування місяця та дня (повертає `true` за 1 день до 16-річчя). Статус змінено на `Reopened`. |
