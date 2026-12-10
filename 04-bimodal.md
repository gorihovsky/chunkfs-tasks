# Bimodal CDC

**Источник:** Erik Kruus, Cristian Ungureanu, Cezary Dubnicki, "Bimodal Content Defined Chunking for Backup Streams", File and Storage Technologies (FAST), 2010

**Встроить алгоритм:** Bimodal CDC (Kruus, Ungureanu, Dubnicki FAST 2010): чанки уже известные в индексе оставляются крупными, новые крупные чанки пере-нарезаются на мелкие.

**Выполнить улучшение:** счётчики обращений к индексу (lookups/hits/misses) и метрика памяти индекса (число записей, размер ключа).
