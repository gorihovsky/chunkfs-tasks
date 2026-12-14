# LMC (Local Maximum Chunking)

**Приоритет:** P1 (critical) · **Этап:** Stage A · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09.

**Источник:** N. Bjørner, A. Blass, Y. Gurevich, "Content-dependent chunking for differential compression, the local maximum approach", Journal of Computer and System Sciences, vol. 76, no. 3-4, pp. 154–203, 2010 (DOI 10.1016/j.jcss.2009.06.004).

**Материалы:**
- Первоисточник (см. выше).
- Обзор: arXiv:2409.06066 — LMC относится к классу local extrema (AE/RAM/MII); граница — позиция локального максимума байта в окне, без хешей.

**Встроить алгоритм:** LMC-чанкер в `src/chunkers/lmc.rs`: функция `local_max_boundary(window)` как отдельный модуль + unit-тесты на искусственных окнах; полная интеграция (реестр, CLI, бенч).

**Выполнить улучшение:** criterion-бенч «только нарезка» (без хеша и хранилища): MB/s и instr/byte против Rabin/FastCDC; параметры окна w и связь с μ.

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — AE, RAM (тот же класс), RabinCDC, FastCDC; (3) метрики — throughput, instr/byte, avg/SD чанка, dedup ratio; (4) sweep по окну w; (5) CSV-отчёт + вывод: даёт ли local-extrema класс выигрыш по variance без потери throughput.
