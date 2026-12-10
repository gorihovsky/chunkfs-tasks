# ChunkStash

**Источник:** Biplob K. Debnath, Sudipta Sengupta, Jin Li, "Chunkstash: Speeding Up Inline Storage Deduplication Using Flash Memory", USENIX ATC, 2010

**Встроить алгоритм:** ChunkStash (Debnath, Sengupta, Li ATC 2010): метаданные чанков в логарифмическом «дисковом» хранилище, фильтр Блума в RAM; один flash read на lookup.

**Выполнить улучшение:** имитация двухуровневого хранилища (RAM-кеш + «диск») с учётом доли cache hit и числа чтений с «диска».
