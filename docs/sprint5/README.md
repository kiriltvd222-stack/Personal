# Спринт 5 «Регресійне тестування та звіт про якість релізу v2.0.0»

**Команда:** Personal QA Team (група ФБ-42)  
**Керівник тестування / Скрам-майстер:** Кудря Кіріл  
**Тест-аналітик:** Сиротін Максим  
**Інженер з тестування (SDET):** Ходячих Нікіта  
**Продукт:** П3 «Персонал+» (`ua.kpi.tzyapz.personal` v2.0.0 + demo OrangeHRM OS 5.9)  
**Трекер дефектів:** [GitHub Issues](https://github.com/kiriltvd222-stack/Personal/issues)  

---

## 1. Резюме релізу (Executive Summary)
- **Рішення щодо випуску:** **No-Go** (продукт не рекомендовано до релізу без усунення виявлених дефектів).
- **Три визначальні показники:**
  1. **Відкриті регресійні дефекти:** `1` (`BUG-011` / Issue `#12` у `LeaveCalculator.canRequest`, порушення безумовного критерію `К4 = 0`).
  2. **Частка пройдених кейсів (Pass Rate):** `88,75%` (`71 Passed`, `9 Failed`, `1 Blocked` із `81` перевірки; поріг критерію `К3 ≥ 90%` не досягнуто).
  3. **Покриття вимог High:** `90,91%` (`20 / 22` вимог `High`; не покриті вимоги безпеки `S-10`, `S-20`, поріг `К2 = 100%` не досягнуто).

## 2. Зведені результати регресійного прогону (03.12.2026)
- **Юніт-тести JUnit 5 (`mvn clean test`, `v2.0.0`):** `Tests run: 53, Failures: 3, Errors: 0, Skipped: 0` (`Pass rate: 94,34%` проти `83,02%` у `v1.0.0`; логи у `surefire-v1/` та `surefire-v2/`).
- **UI-тести Selenium WebDriver (`surefire-ui/`):** `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0` (`Pass rate: 100%`).
- **Ручні тест-кейси (demo OrangeHRM OS 5.9):** `22` кейси (`15 Passed`, `6 Failed`, `1 Blocked` — `TC-009` заблоковано через відсутність поля РНОКПП, `BUG-002`).

## 3. Статус дефектів (v1 → v2.0.0)
- **Закриті після верифікації (`Closed`):**
  - `#8` (`BUG-007`, `BL-50`) — `PayrollCalculator.net`: виправлено формулу військового збору.
  - `#10` (`BUG-009`, `BL-80`) — `EmployeeValidator.isValidTaxId`: виправлено перевірку довжини РНОКПП.
- **Повторно відкриті (`Reopened`):**
  - `#9` (`BUG-008`, `BL-60`) — `PayrollCalculator.hourlyRate`: досі використовує `RoundingMode.DOWN` замість `HALF_UP` (`119.04` замість `119.05`).
  - `#11` (`BUG-010`, `BL-80`) — `EmployeeValidator.isOldEnough`: перевіряє лише рік народження без місяця та дня.
- **Новий регресійний дефект (`New / Open`):**
  - `#12` (`BUG-011`, `BL-40`) — `LeaveCalculator.canRequest`: повертає `false` при `duration == balance` (`5 == 5`), хоча у `v1.0.0` тест проходив.
- **Дефекти demo-стенду (`Open`):** `BUG-001`–`BUG-006` (Issues `#1`–`#6`) відтворюються без змін.

## 4. Склад інкременту (`docs/sprint5/`)
- [`quality-report.docx`](quality-report.docx) / [`quality-report.pdf`](quality-report.pdf) — Звіт про якість продукту (титул, резюме, розділи 1–9).
- [`presentation.pdf`](presentation.pdf) — Презентація до фінального захисту (10 слайдів).
- [`regression-plan.md`](regression-plan.md) — План регресії та критерії `Go / No-Go`.
- [`regression-log.xlsx`](regression-log.xlsx) — Журнал регресійного прогону (81 перевірка).
- [`traceability-matrix.xlsx`](traceability-matrix.xlsx) — Матриця простежуваності (усі 41 вимога SRS 1.1).
- [`metrics.md`](metrics.md) — Розрахунок та інтерпретація метрик якості.
- [`defects-regression.md`](defects-regression.md) — Детальний звіт про регресію `BUG-011` та статус ретесту.
- [`surefire-v1/`](surefire-v1/), [`surefire-v2/`](surefire-v2/), [`surefire-ui/`](surefire-ui/) — Звіти Surefire XML/TXT.
- [`review-checklist.md`](review-checklist.md), [`review-engineer.md`](review-engineer.md) — Внутрішні рецензії.
- [`retro-semester.md`](retro-semester.md), [`task-board.md`](task-board.md) — Ретроспектива семестру та таблиця задач.
