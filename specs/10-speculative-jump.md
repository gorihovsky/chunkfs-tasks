# Speculative Jump CDC

**Приоритет:** P2 (optional) · **Этап:** — · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09/10 (boundary diff); нужен baseline Stage A (Gear/Rabin).

**Источник:** X. Jin, H. Liu, C. Ye, X. Liao, H. Jin, Y. Zhang, "Accelerating content-defined chunking for data deduplication based on speculative jump", IEEE Transactions on Parallel and Distributed Systems, 2023 (DOI 10.1109/tpds.2023.3290770).

**Материалы:**
- Первоисточник (см. выше).

**Встроить алгоритм:** speculative-jump CDC в `src/chunkers/specjump.rs`: спекулятивный прыжок через области, где граница маловероятна (по локальной статистике), с последующей верификацией; lookahead helper отдельным модулем + тесты; базовый чанкер — Gear или RabinCDC (параметризуется).

**Выполнить улучшение:** тест эквивалентности границ со скалярной версией без прыжков (100 %); метрики: доля спекулятивно пропущенных байтов, число откатов (мимо границы).

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — базовый чанкер без прыжков, FastCDC, QuickCDC; (3) метрики — throughput, доля пропусков, откаты, avg/SD, dedup ratio; (4) sweep по порогу спекуляции; (5) CSV-отчёт + вывод.
