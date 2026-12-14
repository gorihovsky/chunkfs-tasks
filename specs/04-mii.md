# MII (Minimal Incremental Interval)

**Источник:** C. Zhang, D. Qi, Z. Cai, W. Huang, X. Wang, W. Li, J. Guo, "MII: A novel content defined chunking algorithm for finding incremental data in data synchronization", IEEE Access, vol. 7, pp. 86932–86945, 2019 (DOI 10.1109/access.2019.2926195).

**Материалы:**
- Первоисточник (см. выше).
- Обзор: arXiv:2409.06066 — MII прост алгоритмически, но медлен (~260 MiB/s) из-за 15 % branch mispredicts; выведена формула связи параметра h с μ.

**Встроить алгоритм:** полный MII-чанкер в `src/chunkers/mii.rs`: state machine интервала (отдельный модуль + тесты переходов), интеграция в реестр/CLI, бенч.

**Выполнить улучшение:** сценарий инкрементальной синхронизации: стабильность границ при вставках/удалениях в середине файла; метрика change amplification (сколько байтов затронуто изменением).

**Дизайн эксперимента:** (1) генератор версифицированного набора: файл + локальные вставки/удаления/замены (v0..vN); (2) метрики — доля совпадающих границ между версиями, change amplification, throughput, avg/SD; (3) базлайны — Gear, RabinCDC, PCI; (4) вопрос эксперимента: даёт ли MII лучшую локализацию изменений, чем BSW-чанкеры; (5) CSV-отчёт + вывод.
