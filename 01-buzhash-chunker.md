# Buzhash CDC

**Источник:** J. D. Cohen, "Recursive Hashing Functions for N-Grams", ACM Transactions on Information Systems (TOIS), 1997

**Встроить алгоритм:** чанкер Buzhash CDC (циклический роллинг-хеш, Cohen 1997) в `src/chunkers/`, подключение в `src/chunkers/mod.rs`, CLI и бенчи.

**Выполнить улучшение:** общий property-тестовый набор для всех чанкеров: детерминированность, покрытие всего входа конкатенацией чанков, min/max ограничения, инвариант сегментации (порции по SEG_SIZE с учётом rest дают те же чанки, что и нарезка всего буфера).
