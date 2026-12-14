# Dynamic Prime Chunking

**Приоритет:** P2 (optional) · **Этап:** — · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09. Тема помечена `disputed` в пуле тем (критика методики оценки).

**Источник:** M. Ellappan et al., "Dynamic prime chunking algorithm for data deduplication in cloud storage", KSII Transactions on Internet & Information Systems, vol. 15, no. 4, 2021; обновлённая версия: E. Manogar, S. Abirami, "A smart hybrid content defined chunking algorithm for data deduplication in cloud storage", Soft Computing, 2023 (DOI 10.1007/s00500-023-09290-7).

**Материалы:**
- Первоисточник (см. выше).
- Обзор: arXiv:2409.06066 критикует методику оценки этой группы (throughput не изолирован от SHA-1) — учитывать при эксперименте.

**Встроить алгоритм:** чанкер на динамически генерируемых простых делителях/масках: генератор последовательности простых (отдельный модуль + тест валидности), выбор делителя по статистике данных; интеграция, тесты, бенч.

**Выполнить улучшение:** честная оценка: нарезка измеряется изолированно от хеширования (исправление замечания обзора); сопоставимость параметров min/avg/max с другими чанкерами.

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — Gear, FastCDC, BFBC (как статистический родственник, только для сравнения размеров); (3) метрики — throughput (изолированный), avg/SD, dedup ratio; (4) CSV-отчёт + вывод.
