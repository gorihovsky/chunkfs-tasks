# SALM (Skip-Ahead Local-Maximum Chunking, CPU-адаптация)

**Приоритет:** P2 (optional) · **Этап:** — · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09; нужны baseline'ы класса local extrema (LMC/AE/RAM, Stage A); атомарная задача 15 (lookahead helper) — часть спеки.

**Источник:** L.-C. Chen, X.-Y. Chen, C.-C. Ho, C.-L. Yeh, D.-W. Chang, Y.-M. Chang, "Compute-Efficient Content-Defined Chunking for Deduplication on a Real Processing-in-Memory System", IEEE Transactions on Computers, vol. 76, no. 1, pp. 166–179, 2027 (DOI 10.1109/tc.2026.3742983). Статус: early access — принята в 2026, печатная версия в выпуске Jan 2027; при поиске статьи искать по DOI.

**Материалы:**
- Первоисточник (см. выше) — SALM описан в контексте PIM-архитектуры.
- **Оговорка по платформе:** задача — не PIM-реализация, а CPU-адаптация: упрощённая модель skip-ahead local-maximum без реального PIM-железа; сравнение с PIM-версией статьи — только качественное (доля пропущенных сравнений).
- **Для студента:** печатной версии может ещё не быть — искать статью по DOI (10.1109/tc.2026.3742983). TODO: после выхода выпуска Jan 2027 сверить финальные vol/no/pp (ожидаются 76(1), 166–179) и DOI.

**Встроить алгоритм:** `SalmChunker` в `src/chunkers/salm.rs`: skip-ahead локальный максимум — пропуск избыточного скольжения окна за счёт lookahead (helper из атомарного задания); тесты границ на искусственных окнах.

**Выполнить улучшение:** сравнение с классом local extrema (LMC, AE, RAM) на равных параметрах; метрика доли пропущенных сравнений (экономия вычислений).

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — LMC, AE, RAM, FastCDC; (3) метрики — throughput, сравнений/байт, avg/SD, dedup ratio; (4) вопрос: сохраняет ли CPU-адаптация вычислительную экономию PIM-версии; (5) CSV-отчёт + вывод.
