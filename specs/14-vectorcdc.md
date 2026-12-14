# VectorCDC (SIMD CDC)

**Приоритет:** P1 (critical) · **Этап:** Stage C · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09/10; **обязательное предусловие — атомарная задача 18 (скалярный baseline + тест эквивалентности), Stage C начинается с неё.**

**Источник:** S. Udayashankar et al., "VectorCDC: Accelerating data deduplication with vector instructions", USENIX FAST, 2025 (страницы уточняются; известное начало: p. 513).

**Материалы:**
- Первоисточник (см. выше).
- Смежное: SeqCDC (Middleware 2024, DOI 10.1145/3652892.3700766) — та же группа (Waterloo).

**Обязательное предусловие:** скалярный baseline алгоритма (атомарная задача 18) — до SIMD-версии; тест эквивалентности границ SIMD vs скаляр через boundary diff tool (issue 10) должен давать 100 % совпадение.

**Встроить алгоритм:** SIMD-чанкер в `src/chunkers/vectorcdc.rs`: векторная проверка маски по окну (AVX2/SSE через `std::simd` или интринсики); обязательный скалярный fallback + тест эквивалентности границ SIMD vs скаляр (100 %).

**Выполнить улучшение:** criterion-бенч SIMD vs скаляр vs FastCDC; метрика speedup, затраты на выравнивание/хвосты (unaligned tail).

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные (большие файлы); (2) базлайны — скалярный Gear, FastCDC (v2020); (3) метрики — throughput, speedup, avg/SD, dedup ratio; (4) флаг компиляции при отсутствии AVX2 (fallback-путь); (5) CSV-отчёт + вывод.
