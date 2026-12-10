# Summary Vector (Data Domain)

**Источник:** Benjamin Zhu, Li Kai, Hugo Patterson, "Avoiding the Disk Bottleneck in the Data Domain Deduplication File System", File and Storage Technologies (FAST), 2008

**Встроить алгоритм:** Summary Vector из Data Domain (Zhu, Li, Patterson FAST 2008): фильтр Блума на контейнерах для проверки, что сегмент нов; capped containers.

**Выполнить улучшение:** реестр параметров Bloom filter (m, k) с тестами false-positive rate; метрика utilization контейнеров и реализация compact() для ContainerDatabase.
