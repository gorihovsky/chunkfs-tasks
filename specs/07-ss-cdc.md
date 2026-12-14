# SS-CDC (two-stage parallel CDC)

**Приоритет:** P1 (critical) · **Этап:** Stage C · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09/10 (boundary diff); нужны baseline'ы Stage A (Gear/Rabin); атомарная задача 13 (parallel wrapper) — опционально.

**Источник:** F. Ni, X. Lin, S. Jiang, "SS-CDC: A two-stage parallel content-defined chunking for deduplicating backup storage", Proceedings of the 12th ACM International Conference on Systems and Storage (SYSTOR), 2019, pp. 86–96 (DOI 10.1145/3319647.3325834).

**Материалы:**
- Первоисточник (см. выше).
- Смежные: Parallel CDC (Xia et al., FGCS 2019, DOI 10.1016/j.future.2019.02.008), MUCH (IEEE TC 2014).

**Встроить алгоритм:** двухэтапный параллельный чанкер в `src/chunkers/sscdc.rs`: этап 1 — грубый поиск границ по независимым блокам (rayon/threads), этап 2 — уточнение на стыках; инвариант: границы идентичны последовательному базовому чанкеру (тест эквивалентности обязателен).

**Выполнить улучшение:** бенч масштабирования по потокам (1/2/4/8), метрика накладных расходов второго этапа (доля байтов, пересчитанных на стыках).

**Дизайн эксперимента:** (1) датасеты — большие файлы (100 МБ+) всех типов генератора; (2) базовый чанкер — Gear и RabinCDC (SS-CDC ортогонален базовому алгоритму); (3) метрики — throughput по числу потоков, speedup vs sequential, доля пересчёта; (4) проверка инварианта границ 100 %; (5) CSV-отчёт + вывод.
