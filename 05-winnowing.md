# Winnowing

**Источник:** Saul Schleimer, Daniel Shawcross Wilkerson, Alex Aiken, "Winnowing: Local Algorithms for Document Fingerprinting", ACM SIGMOD, 2003

**Встроить алгоритм:** адаптация Winnowing (Schleimer et al. SIGMOD 2003) к нарезке: cut выбираются по тесту winnowing с окном w и порогом t, минимальное расстояние между cut'ами гарантировано.

**Выполнить улучшение:** генератор версифицированного набора (файл + местные вставки/удаления/замены) и метрика modification overhead index (Eshghi & Tang 2005).
