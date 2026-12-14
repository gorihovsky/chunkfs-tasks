# PCI (Parity Check of Interval)

**Приоритет:** P1 (critical) · **Этап:** Stage B · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09.

**Источник:** C. Zhang, D. Qi, W. Li, J. Guo, "Function of content defined chunking algorithms in incremental synchronization", IEEE Access, vol. 8, pp. 5316–5330, 2020 (DOI 10.1109/access.2019.2963625).

**Материалы:**
- Первоисточник (см. выше).
- Обзор: arXiv:2409.06066 — PCI = Parity Check of Interval, CDC без хешей; используется также в FPGA-реализациях (IEEE Access 2022, DOI 10.1109/access.2022.3196775).

**Встроить алгоритм:** полный PCI-чанкер в `src/chunkers/pci.rs`: предикат границы `is_boundary` по чётности (parity) интервала вынесен в отдельный модуль с unit-тестами; интеграция в реестр, CLI, criterion-бенч.

**Выполнить улучшение:** аналитика производительности без хешей: IPC и branch-misprediction rate (обзор показывает, что у родственных алгоритмов MII худший branch-профиль); сравнение предиката с AE/RAM.

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — AE, RAM, RabinCDC, FastCDC; (3) метрики — throughput MB/s, instr/byte, IPC, mispredict rate, avg/SD чанка, dedup ratio; (4) параметры нарезки — одинаковые min/avg/max у всех; (5) CSV-отчёт + вывод: стоит ли PCI без хешей своих издержек.
