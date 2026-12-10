# SiLo

**Источник:** Wen Xia, Hong Jiang, Dan Feng, Yu Hua, "SiLo: A Similarity-Locality Based Near-Exact Deduplication Scheme with Low RAM Overhead and High Throughput", USENIX ATC, 2011

**Встроить алгоритм:** SiLo (Xia et al. ATC 2011): выбор файлов по similarity и по locality через фильтр Блума контейнеров.

**Выполнить улучшение:** метрики локальности (сколько контейнеров затрагивается одним файлом, фрагментация контейнеров), capped containers, compact() для ContainerDatabase.
