# SALM (Skip-Ahead Local-Maximum Chunking, CPU-адаптация)

**Источник:** L.-C. Chen, X.-Y. Chen, C.-C. Ho, C.-L. Yeh, D.-W. Chang, Y.-M. Chang, "Compute-Efficient Content-Defined Chunking for Deduplication on a Real Processing-in-Memory System", IEEE Transactions on Computers, vol. 76, no. 1, pp. 166–179, 2027 (DOI 10.1109/tc.2026.3742983).

**Материалы:**
- Первоисточник (см. выше) — SALM описан в контексте PIM-архитектуры; задача — адаптация алгоритма под CPU без PIM-железа.

**Встроить алгоритм:** `SalmChunker` в `src/chunkers/salm.rs`: skip-ahead локальный максимум — пропуск избыточного скольжения окна за счёт lookahead (helper из атомарного задания); тесты границ на искусственных окнах.

**Выполнить улучшение:** сравнение с классом local extrema (LMC, AE, RAM) на равных параметрах; метрика доли пропущенных сравнений (экономия вычислений).

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — LMC, AE, RAM, FastCDC; (3) метрики — throughput, сравнений/байт, avg/SD, dedup ratio; (4) вопрос: сохраняет ли CPU-адаптация вычислительную экономию PIM-версии; (5) CSV-отчёт + вывод.
