# MUCH

**Источник:** Youjip Won, Kyeongyeol Lim, Jae-Hong Min, "MUCH: Multithreaded Content-Based File Chunking", IEEE Transactions on Computers, 2014

**Встроить алгоритм:** MUCH (Won, Lim, Min IEEE TC 2014): многопоточная нарезка с инвариантом результата.

**Выполнить улучшение:** в StorageWriter наложить pipeline «нарезка → хеш → запись»: chunking и hashing идут параллельно; измерить время сохранения данных в базу (save_time).
