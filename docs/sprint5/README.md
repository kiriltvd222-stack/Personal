# Спринт 5 «Регресійне тестування та звіт про якість релізу v2.0.0»

**Команда:** Personal QA Team (група ФБ-42)  
**Керівник тестування / Скрам-майстер:** Кудря Кіріл  
**Тест-аналітик:** Сиротін Максим  
**Інженер з тестування (SDET):** Ходячих Нікіта  
**Продукт:** П3 «Персонал+» (`ua.kpi.tzyapz.personal` v2.0.0 + demo OrangeHRM OS 5.9)  
**Трекер дефектів:** [GitHub Issues (`#1`–`#14`)](https://github.com/kiriltvd222-stack/Personal/issues)  

---

## 1. Резюме релізу (Executive Summary)
- **Рішення щодо випуску:** **No-Go** (реліз `v2.0.0` не рекомендовано до випуску без усунення виявлених дефектів).
- **Три визначальні показники:**
  1. **Відкриті регресійні дефекти:** `1` (`BUG-011` / Issue `#12` у `LeaveCalculator.canRequest`, порушення безумовного критерію `К4 = 0`).
  2. **Частка пройдених кейсів (Pass Rate):** `88,75%` (`71 Passed`, `9 Failed`, `1 Blocked` із `81` перевірки; поріг критерію `К3 ≥ 90%` не досягнуто).
  3. **Покриття вимог High:** `90,91%` (`20 / 22` вимог `High`; не покриті вимоги безпеки `S-10`, `S-20`, поріг `К2 = 100%` не досягнуто).

## 2. Зведені результати регресійного прогону
- **Юніт-тести JUnit 5 (`03.12.2026`, `v2.0.0`):** `53` запуски (`50 Passed`, `3 Failed`, `0 Skipped`; `Pass rate: 94,34%` проти `83,02%` у `v1.0.0`; логи у `surefire-v1/` та `surefire-v2/`).
- **UI-тести Selenium WebDriver (`07.12.2026`, `surefire-ui/`):** `6` тестів (`6 Passed`, `0 Failed`, `0 Skipped`; `Pass rate: 100%`).
- **Ручні тест-кейси (`03.12.2026`, demo OrangeHRM OS 5.9):** `22` кейси (`15 Passed`, `6 Failed`, `1 Blocked` — `TC-009` заблоковано через відсутність поля РНОКПП, `BUG-003` / `#3`).
- **Дефекти у трекері (`#1`–`#14`):** усього `13` дефектів (`8` на demo та `5` у бізнес-логіці), із них `11` відкритих (`8` demo `Open` + `2` модуля `Reopened` + `1` регресія `New/Open`) та `2` закритих (`BUG-007` `#8`, `BUG-009` `#10`).

## 3. Склад інкременту (`docs/sprint5/`)
- [`quality-report.docx`](quality-report.docx) / [`quality-report.pdf`](quality-report.pdf) — Звіт про якість продукту (титул, резюме, розділи 1–9, BPMN-схема, 10 User Stories, таблиці).
- [`presentation.pdf`](presentation.pdf) — Презентація до фінального захисту (10 слайдів із розподілом спікерів).
- [`regression-plan.md`](regression-plan.md) — План регресії та критерії `Go / No-Go` (`К1`–`К5` від `01.12.2026`).
- [`regression-log.xlsx`](regression-log.xlsx) — Журнал регресійного прогону (81 перевірка).
- [`traceability-matrix.xlsx`](traceability-matrix.xlsx) — Матриця простежуваності (41 вимога SRS 1.1, 13 дефектів).
- [`metrics.md`](metrics.md) — Розрахунок та інтерпретація 7 метрик якості.
- [`defects-regression.md`](defects-regression.md) — Детальний звіт про регресію `BUG-011` (`#12`) та статус ретесту.
- [`surefire-v1/`](surefire-v1/), [`surefire-v2/`](surefire-v2/), [`surefire-ui/`](surefire-ui/) — Звіти Surefire XML/TXT.
- [`review-checklist.md`](review-checklist.md), [`review-engineer.md`](review-engineer.md) — Внутрішня та взаємна рецензії.
- [`retro-semester.md`](retro-semester.md), [`tasks.md`](tasks.md) — Ретроспектива семестру та таблиця задач.
