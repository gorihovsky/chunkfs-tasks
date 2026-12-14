# Gear

**Приоритет:** P1 (critical) · **Этап:** Stage A · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09; атомарная задача 1 (полный Gear-чанкер) — это и есть основа спеки, SIMD-вариант (задача 2) — опционально.

**Источник:** W. Xia, H. Jiang, D. Feng, L. Tian, M. Fu, Y. Zhou, "Ddelta: A deduplication-inspired fast delta compression approach", Performance Evaluation, vol. 79, pp. 258–272, 2014 — Gear (маскированный rolling-хеш на таблице `gear[]`) представлен в этой статье.

**Материалы:**
- Первоисточник (см. выше).
- Обзор: arXiv:2409.06066 — Gear быстрее всех BSW-чанкеров в их тестах; обзор называет Gear+NC+AE лучшим выбором CDC.

**Встроить алгоритм:** `GearChunker` в `src/chunkers/gear.rs`: rolling-хеш `hash = (hash << 1) + gear[byte]`, граница по `hash & mask == 0`; экспорт, регистрация, CLI, criterion-бенч. Не путать с пост-оптимизацией Ddelta (та исключена).

**Выполнить улучшение:** property-тесты инвариантов (покрытие входа, монотонность границ, инвариант сегментации по SEG_SIZE); сравнение throughput с FastCDC.

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — RabinCDC, FastCDC (v2020), AE; (3) метрики — throughput, avg/SD, dedup ratio, instr/byte; (4) варианты μ; (5) подтверждение тезиса обзора «Gear — самый быстрый BSW»; CSV-отчёт + вывод.
