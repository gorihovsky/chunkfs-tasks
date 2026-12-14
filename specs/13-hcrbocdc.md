# HcrboCDC (Historical Chunk Reuse + Boundary Stability Optimization)

**Источник:** K. Meng, M. Li, H. Zhou, L. Cao, "Efficient Incremental Backup Chunking Algorithm Based on Historical Chunk Reuse and Boundary Stability Optimization", 2025 IEEE 31st International Conference on Parallel and Distributed Systems (ICPADS) (DOI 10.1109/icpads67057.2025.11323127).

**Материалы:**
- Первоисточник (см. выше).

**Обязательное предусловие:** атомарная задача 16 (reuse-index helper) — индекс последних чанков и переиспользование границы при вставке/удалении; полная тема 13 строится поверх этого helper'а, не с нуля.

**Встроить алгоритм:** stateful CDC в `src/chunkers/hcrbocdc.rs`: индекс прошлых границ (Chunk Fingerprint Index) по хешам чанков; при повторной нарезке изменённого файла переиспользовать прежние границы вне изменённых областей; оптимизация стабильности границ (boundary stability). Реализация опирается на reuse-index helper (задача 16).

**Выполнить улучшение:** интеграция со сценарием инкрементального редактирования (инфраструктура chunkfs): метрика доли переиспользованных границ и сокращения вычислений (байты, не просканированные повторно).

**Дизайн эксперимента:** (1) набор из N версий одного файла (v0..vN) с локальными правками между версиями (генератор incremental); (2) метрики — доля переиспользованных границ, экономия сканирования (байты/время), стабильность границ, throughput, dedup ratio; (3) базлайны — Gear/FastCDC без истории (полный пересканинг); (4) вопрос: насколько выигрывает инкрементальный бэкап; (5) CSV-отчёт + вывод.
