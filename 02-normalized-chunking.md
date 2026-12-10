# Normalized Chunking (NC)

**Источник:** Wen Xia, Yukun Zhou, Hong Jiang, Dan Feng, Yu Hua, Yuchong Hu, Yucheng Zhang, Qing Liu, "FastCDC: A Fast and Efficient Content-Defined Chunking Approach for Data Deduplication", USENIX ATC, 2016

**Встроить алгоритм:** NC из FastCDC (2016) как переиспользуемая обёртка: если размер текущего чанка превышает avg, не находя cut, вероятность cut снижается (уменьшается mask), чтобы распределение размеров попадало в заданный регион.

**Выполнить улучшение:** метрики распределения размеров в отчёте: стандартное отклонение, коэффициент вариации, доля чанков, обрезанных по min/max, квантили p5/p50/p95.
