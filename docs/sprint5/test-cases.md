# Регресійні тест-кейси модуля «Персонал+» — Sprint 5

- Об’єкт: `ua.kpi.tzyapz.personal`, v1.0.0 → v2.0.0; вимоги BL-10–BL-80.
- Тест-аналітик: Сиротін Максим; виконавець прогону v2: Ходячих Нікіта (25.11.2026, за повідомленням команди).
- Джерела: [кейси v1](../sprint4/test-cases.md), [підсумок v1](../sprint4/qa-personal/docs/surefire-summary.md), [XML/TXT Surefire v2](attachments/surefire-reports/), [код тестів v2](qa-personal/src/test/java/ua/kpi/tzyapz/personal/).

## Підсумок прогону JUnit

| Версія | Запуски | Passed | Failed | Errors | Skipped | Pass rate |
|---|---:|---:|---:|---:|---:|---:|
| v1.0.0 | 53 | 44 | 9 | 0 | 0 | 83,02 % |
| v2.0.0 | 53 | 50 | 3 | 0 | 0 | 94,34 % |

Стабільні запуски: 43 Passed → Passed; виправлені: 7 Failed → Passed; невиправлені: 2 Failed → Failed; нова регресія: 1 Passed → Failed. Приріст pass rate: 11,32 в.п.

## 1. Результати 46 задокументованих тест-кейсів

Один метод JUnit може охоплювати декілька TC через `assertAll`, а параметризований метод — мати кілька запусків на один TC. Тому 46 рядків нижче не є знаменником для метрики 53 запусків. Статуси окремих TC у групах відновлено з коду тестів, деталізації падінь і підсумку v1; це не окремі записи Surefire.

### 1. Модуль `LeaveCalculator` (`BL-10` — `BL-40`)

| ID | Вимога | Метод | Тип тесту | Вхідні дані | Expected | v1 | v2 | Issue | Коментар |
|---|---|---|---|---|---|---|---|---|---|
| TC-01 | BL-10 | `LeaveCalculatorTest#accruedCalculatesWithYearlyCap` | Граничний | `monthsWorked = 0` | `0` | Passed | Passed | — | — |
| TC-02 | BL-10 | `LeaveCalculatorTest#accruedCalculatesWithYearlyCap` | Позитивний | `monthsWorked = 6` | `12` | Passed | Passed | — | — |
| TC-03 | BL-10 | `LeaveCalculatorTest#accruedCalculatesWithYearlyCap` | Граничний | `monthsWorked = 12` | `24` | Passed | Passed | — | — |
| TC-04 | BL-10 | `LeaveCalculatorTest#accruedCalculatesWithYearlyCap` | Граничний (ліміт) | `monthsWorked = 13` | `24` (не перевищує `MAX_ACCRUAL_PER_YEAR`) | Failed | Passed | — | Річний ліміт відновлено; окремий Issue у звіті v1 не зазначено. |
| TC-05 | BL-10 | `LeaveCalculatorTest#accruedNegativeThrows` | Негативний | `monthsWorked = -1` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-06 | BL-20 | `LeaveCalculatorTest#carryOverCapsAtMax` | Граничний | `unused = 0` | `0` | Passed | Passed | — | — |
| TC-07 | BL-20 | `LeaveCalculatorTest#carryOverCapsAtMax` | Позитивний | `unused = 3` | `3` | Passed | Passed | — | — |
| TC-08 | BL-20 | `LeaveCalculatorTest#carryOverCapsAtMax` | Граничний | `unused = 5` | `5` | Passed | Passed | — | — |
| TC-09 | BL-20 | `LeaveCalculatorTest#carryOverCapsAtMax` | Граничний (ліміт) | `unused = 6` | `5` (обмежується `MAX_CARRY_OVER`) | Passed | Passed | — | — |
| TC-10 | BL-20 | `LeaveCalculatorTest#carryOverNegativeThrows` | Негативний | `unused = -1` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-11 | BL-30 | `LeaveCalculatorTest#durationDaysCountsWorkingDaysInclusive` | Граничний (1 будній день) | `start = 2026-11-16` (Пн), `end = 2026-11-16` (Пн) | `1` (обидві межі включно) | Failed | Passed | — | Кінцева дата включається; Issue у звіті v1 не зазначено. |
| TC-12 | BL-30 | `LeaveCalculatorTest#durationDaysCountsWorkingDaysInclusive` | Граничний (1 вихідний день) | `start = 2026-11-14` (Сб), `end = 2026-11-14` (Сб) | `0` | Passed | Passed | — | — |
| TC-13 | BL-30 | `LeaveCalculatorTest#durationDaysCountsWorkingDaysInclusive` | Позитивний (повний тиждень) | `start = 2026-11-16` (Пн), `end = 2026-11-20` (Пт) | `5` | Failed | Passed | — | Кінцева дата включається; Issue у звіті v1 не зазначено. |
| TC-14 | BL-30 | `LeaveCalculatorTest#durationDaysCountsWorkingDaysInclusive` | Позитивний (із вихідними) | `start = 2026-11-13` (Пт), `end = 2026-11-16` (Пн) | `2` (Сб та Нд не враховуються) | Failed | Passed | — | Кінцева дата включається; Issue у звіті v1 не зазначено. |
| TC-15 | BL-30 | `LeaveCalculatorTest#durationDaysInvalidDatesThrow` | Негативний (`start > end`) | `start = 2026-11-20`, `end = 2026-11-16` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-16 | BL-30 | `LeaveCalculatorTest#durationDaysInvalidDatesThrow` | Негативний (`null`) | `start = null`, `end = 2026-11-16` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-17 | BL-40 | `LeaveCalculatorTest#canRequestBoundaryChecks` | Граничний (`duration = 0`) | `balance = 5`, `duration = 0` | `false` | Passed | Passed | — | — |
| TC-18 | BL-40 | `LeaveCalculatorTest#canRequestBoundaryChecks` | Граничний (`duration = 1`) | `balance = 5`, `duration = 1` | `true` | Passed | Passed | — | — |
| TC-19 | BL-40 | `LeaveCalculatorTest#canRequestBoundaryChecks` | Граничний (`duration == balance`) | `balance = 5`, `duration = 5` | `true` | Passed | Failed | [BUG-011](https://github.com/kiriltvd222-stack/Personal/issues/12) | Регресія: true → false. |
| TC-20 | BL-40 | `LeaveCalculatorTest#canRequestBoundaryChecks` | Граничний (`duration > balance`) | `balance = 5`, `duration = 6` | `false` | Passed | Passed | — | — |

### 2. Модуль `PayrollCalculator` (`BL-50` — `BL-70`)

| ID | Вимога | Метод | Тип тесту | Вхідні дані | Expected | v1 | v2 | Issue | Коментар |
|---|---|---|---|---|---|---|---|---|---|
| TC-21 | BL-50 | `PayrollCalculatorTest#netCalculatesCorrectlyForValidGross` | Граничний | `gross = 0.00` | `0.00` | Passed | Passed | — | — |
| TC-22 | BL-50 | `PayrollCalculatorTest#netCalculatesCorrectlyForValidGross` | Позитивний | `gross = 10000.00` | `7700.00` (10000 - 1800 ПДФО - 500 ВЗ) | Failed | Passed | [BUG-007](https://github.com/kiriltvd222-stack/Personal/issues/8) | Виправлено військовий збір. |
| TC-23 | BL-50 | `PayrollCalculatorTest#netCalculatesCorrectlyForValidGross` | Позитивний (округлення `HALF_UP`) | `gross = 12345.67` | `9506.17` (9506.1659 округлено `HALF_UP`) | Failed | Passed | [BUG-007](https://github.com/kiriltvd222-stack/Personal/issues/8) | Виправлено військовий збір. |
| TC-24 | BL-50 | `PayrollCalculatorTest#netThrowsOnNegativeOrNull` | Негативний | `gross = -100.00` або `null` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-25 | BL-60 | `PayrollCalculatorTest#hourlyRateCalculatesCorrectly` | Граничний | `monthly = 0.00` | `0.00` | Passed | Passed | — | — |
| TC-26 | BL-60 | `PayrollCalculatorTest#hourlyRateCalculatesCorrectly` | Позитивний (точне ділення) | `monthly = 16800.00` | `100.00` | Passed | Passed | — | — |
| TC-27 | BL-60 | `PayrollCalculatorTest#hourlyRateCalculatesCorrectly` | Граничний (округлення `HALF_UP`) | `monthly = 20000.00` | `119.05` (20000 / 168 = 119.0476... -> `HALF_UP`) | Failed | Failed | [BUG-008](https://github.com/kiriltvd222-stack/Personal/issues/9) | 119.04 замість 119.05; Reopened. |
| TC-28 | BL-60 | `PayrollCalculatorTest#hourlyRateThrowsOnNegativeOrNull` | Негативний | `monthly = -1.00` або `null` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-29 | BL-70 | `PayrollCalculatorTest#overtimePayCalculatesCorrectly` | Граничний (0 годин) | `monthly = 16800.00`, `hours = 0` | `0.00` | Passed | Passed | — | — |
| TC-30 | BL-70 | `PayrollCalculatorTest#overtimePayCalculatesCorrectly` | Позитивний (дробові години) | `monthly = 16800.00`, `hours = 2.5` | `375.00` (100.00 * 1.5 * 2.5) | Passed | Passed | — | — |
| TC-31 | BL-70 | `PayrollCalculatorTest#overtimePayThrowsOnNegativeHours` | Негативний | `monthly = 16800.00`, `hours = -1` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |

### 3. Модуль `EmployeeValidator` (`BL-80`)

| ID | Вимога | Метод | Тип тесту | Вхідні дані | Expected | v1 | v2 | Issue | Коментар |
|---|---|---|---|---|---|---|---|---|---|
| TC-32 | BL-80 | `EmployeeValidatorTest#isValidEmailReturnsTrueForValidAddress` | Позитивний | `"ivan.petrenko@personal.plus"` | `true` | Passed | Passed | — | — |
| TC-33 | BL-80 | `EmployeeValidatorTest#isValidEmailReturnsFalseForInvalidAddress` | Негативний (без зони / `@` / `null`) | `"ivan@localhost"`, `""`, `null` | `false` для кожного випадку | Passed | Passed | — | — |
| TC-34 | BL-80 | `EmployeeValidatorTest#isValidTaxIdReturnsTrueForTenDigits` | Позитивний (рівно 10 цифр) | `"1234567890"` | `true` | Passed | Passed | — | — |
| TC-35 | BL-80 | `EmployeeValidatorTest#isValidTaxIdReturnsFalseForNineDigits` | Граничний (9 цифр) | `"123456789"` | `false` | Failed | Passed | [BUG-009](https://github.com/kiriltvd222-stack/Personal/issues/10) | Виправлено довжину РНОКПП. |
| TC-36 | BL-80 | `EmployeeValidatorTest#isValidTaxIdReturnsFalseForElevenDigits` | Граничний (11 цифр) | `"12345678901"` | `false` | Passed | Passed | — | — |
| TC-37 | BL-80 | `EmployeeValidatorTest#isValidTaxIdReturnsFalseForLettersOrEmpty` | Негативний (літери / `null`) | `"12345abcde"`, `""`, `null` | `false` | Passed | Passed | — | — |
| TC-38 | BL-80 | `EmployeeValidatorTest#isHireDateValidReturnsTrueForPastDate` | Позитивний (дата в минулому) | `hireDate = 2026-11-11`, `today = 2026-11-12` | `true` | Passed | Passed | — | — |
| TC-39 | BL-80 | `EmployeeValidatorTest#isHireDateValidReturnsTrueForToday` | Граничний (сьогодні) | `hireDate = 2026-11-12`, `today = 2026-11-12` | `true` | Passed | Passed | — | — |
| TC-40 | BL-80 | `EmployeeValidatorTest#isHireDateValidReturnsFalseForFutureDate` | Граничний (завтра) | `hireDate = 2026-11-13`, `today = 2026-11-12` | `false` | Passed | Passed | — | — |
| TC-41 | BL-80 | `EmployeeValidatorTest#isHireDateValidThrowsOnNull` | Негативний (`null`) | `hireDate = null`, `today = 2026-11-12` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-42 | BL-80 | `EmployeeValidatorTest#isOldEnoughReturnsTrueForExactlySixteen` | Граничний (рівно 16 років) | `birthDate = 2010-11-12`, `hireDate = 2026-11-12` | `true` | Passed | Passed | — | — |
| TC-43 | BL-80 | `EmployeeValidatorTest#isOldEnoughReturnsFalseOneDayBeforeSixteen` | Граничний (16 років без 1 дня) | `birthDate = 2010-11-13`, `hireDate = 2026-11-12` | `false` | Failed | Failed | [BUG-010](https://github.com/kiriltvd222-stack/Personal/issues/11) | true замість false; Reopened. |
| TC-44 | BL-80 | `EmployeeValidatorTest#isOldEnoughThrowsOnNull` | Негативний (`null`) | `birthDate = null`, `hireDate = 2026-11-12` | Виняток `IllegalArgumentException` | Passed | Passed | — | — |
| TC-45 | BL-80 | `EmployeeValidatorTest#validateReturnsEmptyListWhenAllFieldsValid` | Позитивний (усі поля коректні) | `email="ivan@personal.plus"`, `taxId="1234567890"`, `birth=2000-01-01`, `hire=2026-11-12`, `today=2026-11-12` | Порожній список `[]` | Passed | Passed | — | — |
| TC-46 | BL-80 | `EmployeeValidatorTest#validateReturnsAllErrorCodesWhenAllFieldsInvalid` | Негативний (помилки в усіх полях) | `email="bad"`, `taxId="123"`, `birth=2012-01-01`, `hire=2026-12-01`, `today=2026-11-12` | Список `["EMAIL", "TAX_ID", "HIRE_DATE", "AGE"]` | Failed | Passed | [BUG-009](https://github.com/kiriltvd222-stack/Personal/issues/10) | Код TAX_ID присутній. |

## 2. Порівняння 53 запусків JUnit

v1: статуси відновлено за збереженим підсумковим звітом, який перелічує 9 падінь. Первинні XML v1 у наданому архіві відсутні. v2: статуси взято безпосередньо з XML Surefire. Для додаткових параметрів (наприклад, 1 місяць) вказано найближчу групу TC, а не вигаданий новий ID.

| Клас / тест (індекс запуску) | TC | Вимога | v1 | v2 | Дефект |
|---|---|---|---|---|---|
| `LeaveCalculatorTest#accruedCalculatesWithYearlyCap[1]` | TC-01 | BL-10 | Passed | Passed | — |
| `LeaveCalculatorTest#accruedCalculatesWithYearlyCap[2]` | TC-01–04 (дод. параметр: 1 місяць) | BL-10 | Passed | Passed | — |
| `LeaveCalculatorTest#accruedCalculatesWithYearlyCap[3]` | TC-02 | BL-10 | Passed | Passed | — |
| `LeaveCalculatorTest#accruedCalculatesWithYearlyCap[4]` | TC-03 | BL-10 | Passed | Passed | — |
| `LeaveCalculatorTest#accruedCalculatesWithYearlyCap[5]` | TC-04 | BL-10 | Failed | Passed | Не зазначено у звіті v1 |
| `LeaveCalculatorTest#accruedCalculatesWithYearlyCap[6]` | TC-04 | BL-10 | Failed | Passed | Не зазначено у звіті v1 |
| `LeaveCalculatorTest#accruedNegativeThrows` | TC-05 | BL-10 | Passed | Passed | — |
| `LeaveCalculatorTest#carryOverCapsAtMax[1]` | TC-06 | BL-20 | Passed | Passed | — |
| `LeaveCalculatorTest#carryOverCapsAtMax[2]` | TC-07 | BL-20 | Passed | Passed | — |
| `LeaveCalculatorTest#carryOverCapsAtMax[3]` | TC-08 | BL-20 | Passed | Passed | — |
| `LeaveCalculatorTest#carryOverCapsAtMax[4]` | TC-09 | BL-20 | Passed | Passed | — |
| `LeaveCalculatorTest#carryOverCapsAtMax[5]` | TC-09 | BL-20 | Passed | Passed | — |
| `LeaveCalculatorTest#carryOverNegativeThrows` | TC-10 | BL-20 | Passed | Passed | — |
| `LeaveCalculatorTest#durationDaysCountsWorkingDaysInclusive` | TC-11, TC-12, TC-13, TC-14 | BL-30 | Failed | Passed | Не зазначено у звіті v1 |
| `LeaveCalculatorTest#durationDaysInvalidDatesThrow` | TC-15, TC-16 | BL-30 | Passed | Passed | — |
| `LeaveCalculatorTest#canRequestBoundaryChecks` | TC-17, TC-18, TC-19, TC-20 | BL-40 | Passed | Failed | [BUG-011](https://github.com/kiriltvd222-stack/Personal/issues/12) |
| `PayrollCalculatorTest#netCalculatesCorrectlyForValidGross[1]` | TC-21 | BL-50 | Passed | Passed | — |
| `PayrollCalculatorTest#netCalculatesCorrectlyForValidGross[2]` | TC-22 | BL-50 | Failed | Passed | [BUG-007](https://github.com/kiriltvd222-stack/Personal/issues/8) |
| `PayrollCalculatorTest#netCalculatesCorrectlyForValidGross[3]` | TC-23 | BL-50 | Failed | Passed | [BUG-007](https://github.com/kiriltvd222-stack/Personal/issues/8) |
| `PayrollCalculatorTest#netThrowsOnNegativeOrNull[1]` | TC-24 | BL-50 | Passed | Passed | — |
| `PayrollCalculatorTest#netThrowsOnNegativeOrNull[2]` | TC-24 | BL-50 | Passed | Passed | — |
| `PayrollCalculatorTest#netThrowsOnNegativeOrNull[3]` | TC-24 | BL-50 | Passed | Passed | — |
| `PayrollCalculatorTest#hourlyRateCalculatesCorrectly[1]` | TC-25 | BL-60 | Passed | Passed | — |
| `PayrollCalculatorTest#hourlyRateCalculatesCorrectly[2]` | TC-26 | BL-60 | Passed | Passed | — |
| `PayrollCalculatorTest#hourlyRateCalculatesCorrectly[3]` | TC-27 | BL-60 | Failed | Failed | [BUG-008](https://github.com/kiriltvd222-stack/Personal/issues/9) |
| `PayrollCalculatorTest#hourlyRateThrowsOnNegativeOrNull[1]` | TC-28 | BL-60 | Passed | Passed | — |
| `PayrollCalculatorTest#hourlyRateThrowsOnNegativeOrNull[2]` | TC-28 | BL-60 | Passed | Passed | — |
| `PayrollCalculatorTest#hourlyRateThrowsOnNegativeOrNull[3]` | TC-28 | BL-60 | Passed | Passed | — |
| `PayrollCalculatorTest#overtimePayCalculatesCorrectly[1]` | TC-29 | BL-70 | Passed | Passed | — |
| `PayrollCalculatorTest#overtimePayCalculatesCorrectly[2]` | TC-30 | BL-70 | Passed | Passed | — |
| `PayrollCalculatorTest#overtimePayThrowsOnNegativeHours` | TC-31 | BL-70 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidEmailReturnsTrueForValidAddress` | TC-32 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidEmailReturnsFalseForInvalidAddress[1]` | TC-33 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidEmailReturnsFalseForInvalidAddress[2]` | TC-33 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidEmailReturnsFalseForInvalidAddress[3]` | TC-33 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidEmailReturnsFalseForInvalidAddress[4]` | TC-33 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidEmailReturnsFalseForInvalidAddress[5]` | TC-33 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidTaxIdReturnsTrueForTenDigits` | TC-34 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidTaxIdReturnsFalseForNineDigits` | TC-35 | BL-80 | Failed | Passed | [BUG-009](https://github.com/kiriltvd222-stack/Personal/issues/10) |
| `EmployeeValidatorTest#isValidTaxIdReturnsFalseForElevenDigits` | TC-36 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidTaxIdReturnsFalseForLettersOrEmpty[1]` | TC-37 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidTaxIdReturnsFalseForLettersOrEmpty[2]` | TC-37 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidTaxIdReturnsFalseForLettersOrEmpty[3]` | TC-37 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isValidTaxIdReturnsFalseForLettersOrEmpty[4]` | TC-37 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isHireDateValidReturnsTrueForPastDate` | TC-38 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isHireDateValidReturnsTrueForToday` | TC-39 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isHireDateValidReturnsFalseForFutureDate` | TC-40 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isHireDateValidThrowsOnNull` | TC-41 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isOldEnoughReturnsTrueForExactlySixteen` | TC-42 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#isOldEnoughReturnsFalseOneDayBeforeSixteen` | TC-43 | BL-80 | Failed | Failed | [BUG-010](https://github.com/kiriltvd222-stack/Personal/issues/11) |
| `EmployeeValidatorTest#isOldEnoughThrowsOnNull` | TC-44 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#validateReturnsEmptyListWhenAllFieldsValid` | TC-45 | BL-80 | Passed | Passed | — |
| `EmployeeValidatorTest#validateReturnsAllErrorCodesWhenAllFieldsInvalid` | TC-46 | BL-80 | Failed | Passed | [BUG-009](https://github.com/kiriltvd222-stack/Personal/issues/10) |

## 3. Висновок

У v2 виправлено помилки BL-10, BL-30, BL-50 і частину BL-80 (РНОКПП). Залишилися BUG-008 (BL-60), BUG-010 (BL-80) і новий BUG-011 (BL-40). У звіті v1 для помилок BL-10 і BL-30 немає номерів Issues; їх не підмінено вигаданими посиланнями.

Результати ручних кейсів і WebDriver на поточному demo у наданому архіві відсутні. Цей файл охоплює лише JUnit; він не замінює повний `regression-log.xlsx` та матрицю `traceability-matrix.xlsx` за методичкою.
