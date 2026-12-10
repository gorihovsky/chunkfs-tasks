# LMC (Local Maximum Chunking)

**Источник:** Nikolaj Bjørner, Andreas R. Blass, Yuri G. Gurevich, "Content-Dependent Chunking for Differential Compression, the Local Maximum Approach", Journal of Computer and System Sciences, 2009

**Встроить алгоритм:** LMC (Bjørner, Blass, Gurevich 2009): граница в позиции локального максимума байта в окне; без хешей.

**Выполнить улучшение:** отдельный criterion-бенч, измеряющий только нарезку (без хеша и хранилища): MB/s и инструкций/байт, сравнение с Rabin/FastCDC.
