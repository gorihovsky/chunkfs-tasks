# Sparse Indexing

**Источник:** Mark Lillibridge, Kave Eshghi, Deepavali Bhagwat, Vinay Deolalikar, Greg Trezise, Peter Camble, "Sparse Indexing: Large Scale, Inline Deduplication Using Sampling and Locality", File and Storage Technologies (FAST), 2009

**Встроить алгоритм:** Sparse Indexing (Lillibridge et al. FAST 2009): выборка чанков файла, проверка их в разреженном индексе, загрузка рецептов похожих файлов и дедупликация против них.

**Выполнить улучшение:** учёт обращений к индексу и RAM, затрачиваемого на загрузку манифестов (в Database).
