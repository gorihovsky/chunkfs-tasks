# Темы заданий (chunkfs)

Список из 22 тем для студентов: 15 CDC-чанкеров + 6 чанковых схем дедупликации + 1 исследовательская (AI/ML).
Ограничения: статьи после 2010 (2010 включительно), без SBC/FBC и их производных, только методы, отсутствующие в библиотеке chunkfs.

## CDC-чанкеры

| # | Алгоритм | Год | Первоисточник | Проверка |
|---|----------|-----|---------------|----------|
| 1 | AE (Asymmetric Extremum) | 2015 | Y. Zhang et al., "AE: An Asymmetric Extremum content defined chunking algorithm for fast and bandwidth-efficient data deduplication", IEEE INFOCOM, 2015; расширенная версия: IEEE Transactions on Computers, vol. 66, no. 2, pp. 199–211, 2016 (DOI 10.1109/infocom.2015.7218510; DOI 10.1109/tc.2016.2595565) | Обзор Gregoriadis et al. [22]/[15] |
| 2 | RAM (Rapid Asymmetric Extremum) | 2017 | R. N. Widodo, H. Lim, M. Atiquzzaman, "A new content-defined chunking algorithm for data deduplication in cloud storage", Future Generation Computer Systems, vol. 71, pp. 145–156, 2017 (DOI 10.1016/j.future.2017.02.013) | Обзор [10]; подтверждено |
| 3 | PCI (Parity Check of Interval) | 2020 | C. Zhang, D. Qi, W. Li, J. Guo, "Function of content defined chunking algorithms in incremental synchronization", IEEE Access, vol. 8, pp. 5316–5330, 2020 (DOI 10.1109/access.2019.2963625) | Обзор [11] |
| 4 | MII (Minimal Incremental Interval) | 2019 | C. Zhang, D. Qi, Z. Cai, W. Huang, X. Wang, W. Li, J. Guo, "MII: A novel content defined chunking algorithm for finding incremental data in data synchronization", IEEE Access, vol. 7, pp. 86932–86945, 2019 (DOI 10.1109/access.2019.2926195) | Обзор [16] |
| 5 | Gear | 2014 | W. Xia, H. Jiang, D. Feng, L. Tian, M. Fu, Y. Zhou, "Ddelta: A deduplication-inspired fast delta compression approach", Performance Evaluation, vol. 79, pp. 258–272, 2014 | Обзор [14]; Gear в chunkfs не экспортирован как отдельный чанкер |
| 6 | LMC (Local Maximum Chunking) | 2010 | N. Bjørner, A. Blass, Y. Gurevich, "Content-dependent chunking for differential compression, the local maximum approach", Journal of Computer and System Sciences, vol. 76, no. 3-4, pp. 154–203, 2010 (DOI 10.1016/j.jcss.2009.06.004) | Обзор [21] |
| 7 | SS-CDC (two-stage parallel CDC) | 2019 | F. Ni, X. Lin, S. Jiang, "SS-CDC: A two-stage parallel content-defined chunking for deduplicating backup storage", Proceedings of the 12th ACM International Conference on Systems and Storage (SYSTOR), 2019, pp. 86–96 (DOI 10.1145/3319647.3325834) | Обзор [33] |
| 8 | Bimodal CDC | 2010 | E. Kruus, C. Ungureanu, C. Dubnicki, "Bimodal content defined chunking for backup streams", FAST, 2010 | Crossref |
| 9 | QuickCDC | 2021 | Z. Xu, W. Zhang, "QuickCDC: A quick content defined chunking algorithm based on jumping and dynamically adjusting mask bits", ISPA/BDCloud/SocialCom/SustainCom, 2021 (DOI 10.1109/ispa-bdcloud-socialcom-sustaincom52081.2021.00049) | Crossref |
| 10 | Speculative Jump | 2023 | X. Jin, H. Liu, C. Ye, X. Liao, H. Jin, Y. Zhang, "Accelerating content-defined chunking for data deduplication based on speculative jump", IEEE TPDS, 2023 (DOI 10.1109/tpds.2023.3290770) | Crossref |
| 11 | MUCH | 2014 | Y. Won, K. Lim, J.-H. Min, "MUCH: Multithreaded content-based file chunking", IEEE Transactions on Computers, 2014 (DOI 10.1109/tc.2014.2322600) | Crossref |
| 12 | Dynamic Prime Chunking | 2021 | M. Ellappan et al., "Dynamic prime chunking algorithm for data deduplication in cloud storage", KSII Transactions on Internet & Information Systems, vol. 15, no. 4, 2021 | ⚠️ обзор [26] критикует методику оценки; требует проверки |
| 13 | HcrboCDC (Historical Chunk Reuse + Boundary Stability Optimization) | 2025 | K. Meng, M. Li, H. Zhou, L. Cao, "Efficient Incremental Backup Chunking Algorithm Based on Historical Chunk Reuse and Boundary Stability Optimization", 2025 IEEE 31st International Conference on Parallel and Distributed Systems (ICPADS) (DOI 10.1109/icpads67057.2025.11323127) | Crossref ✅ |
| 14 | VectorCDC (SIMD/vector-instruction CDC) | 2025 | S. Udayashankar et al., "VectorCDC: Accelerating data deduplication with vector instructions", USENIX FAST, 2025, p. 513 | Из списка литературы PIM-статьи; ✅ |
| 15 | SALM (Skip-Ahead Local-Maximum Chunking, PIM-adapted CDC) | 2027 | L.-C. Chen, X.-Y. Chen, C.-C. Ho, C.-L. Yeh, D.-W. Chang, Y.-M. Chang, "Compute-Efficient Content-Defined Chunking for Deduplication on a Real Processing-in-Memory System", IEEE Transactions on Computers, vol. 76, no. 1, pp. 166–179, 2027 (DOI 10.1109/tc.2026.3742983) | Crossref ✅; алгоритм адаптируем под CPU |

## Чанковые схемы дедупликации

| # | Алгоритм | Год | Первоисточник | Проверка |
|---|----------|-----|---------------|----------|
| 16 | SiLo | 2011 | W. Xia, H. Jiang, D. Feng, Y. Hua, "SiLo: a similarity-locality based near-exact deduplication scheme with low RAM overhead and high throughput", USENIX ATC, 2011 | ✅ |
| 17 | I-sieve | 2015 | J. Wang et al., "I-sieve: An inline high performance deduplication system used in cloud storage", Tsinghua Science & Technology, 2015 (DOI 10.1109/TST.2015.7040510) | Crossref |
| 18 | Efficient Hybrid Inline and Out-of-Line Deduplication | 2014 | Y. K. Li, M. Xu, C.-H. Ng, P. P. C. Lee, "Efficient hybrid inline and out-of-line deduplication for backup storage", ACM Transactions on Storage, 2014 (DOI 10.1145/2641572) | Crossref |
| 19 | ChunkStash | 2010 | B. K. Debnath, S. Sengupta, J. Li, "Chunkstash: speeding up inline storage deduplication using flash memory", USENIX ATC, 2010 | ✅ |
| 20 | idedup | 2012 | S. Srinivasan et al., "idedup: Latency-aware, inline data deduplication for primary storage", FAST, 2012 | ⚠️ DOI уточнить |
| 21 | Parallel CDC | 2019 | W. Xia et al., "Accelerating content-defined-chunking based data deduplication by exploiting parallelism", Future Generation Computer Systems, 2019 (DOI 10.1016/j.future.2019.02.008) | Crossref |
| 22 | AI/ML-предсказание границ чанков (исследовательская тема) | 2025+ | Готового первоисточника для дедупликации нет; смежное (NLP): "Is Semantic Chunking Worth the Computational Cost?", NAACL Findings, 2025 (DOI 10.18653/v1/2025.findings-naacl.114) | ⚠️ сырая тема; только для студента, готового к экспериментам |

## Примечания

- **Исключено (до 2010):** Buzhash (1997), Winnowing (2003), Summary Vector (2008), Sparse Indexing (2009), Extreme Binning (2009).
- **Исключено (уже в библиотеке):** FastCDC (FastChunker), FSChunker, LeapCDC, RabinCDC, SeqCDC, SuperCDC, UltraCDC; AE/RAM доступны через cdc-chunkers, но не экспортированы — темы 1–2 остаются (экспорт + интеграция + бенчи).
- **Исключено (SBC/FBC производные):** FBC, BFBC, Bytes Pair Frequency Occurrence.
- **Исключено (пост-оптимизация):** Ddelta, Edelta, MHD, SubChunk, SBC.
- **Gear** — пост-оптимизация Ddelta исключена, но сам Gear (чанкер из этой статьи) — валидная тема (обзор называет Gear+NC+AE лучшим выбором).
- **NC (Normalized Chunking)** — внутренняя техника FastCDC 2016; возможна как необязательная тема «переиспользуемый NC-слой поверх Rabin», в основной список не входит.
- Методы первого шага (общее задание: перенос форка в организацию, базовый рефакторинг) описаны отдельно.
