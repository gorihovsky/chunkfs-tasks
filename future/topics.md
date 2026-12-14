# Темы на будущее (chunkfs)

**Приоритет: P2 (optional)** — берутся по согласованию с преподавателем после закрытия критичного набора (P0+P1).

Схемы дедупликации (16–21) и исследовательская тема (22). Полных спек пока нет — по мере надобности оформляются по формату `specs/`. Атомарные задачи — в `future/atomic-tasks.md`.

**Статусы:** `confirmed` — подтверждено по обзору Gregoriadis et al. (arXiv:2409.06066) и/или независимым источникам; `crossref` — подтверждено Crossref/OpenAlex, DOI сверен; `needs-verification` — требует финальной сверки (DOI/страницы).

## Чанковые схемы дедупликации

| # | Схема | Год | Первоисточник | Статус |
|---|-------|-----|---------------|--------|
| 16 | SiLo | 2011 | W. Xia, H. Jiang, D. Feng, Y. Hua, "SiLo: a similarity-locality based near-exact deduplication scheme with low RAM overhead and high throughput", USENIX ATC, 2011 | confirmed |
| 17 | I-sieve | 2015 | J. Wang et al., "I-sieve: An inline high performance deduplication system used in cloud storage", Tsinghua Science & Technology, 2015 (DOI 10.1109/TST.2015.7040510) | crossref |
| 18 | Efficient Hybrid Inline and Out-of-Line Deduplication | 2014 | Y. K. Li, M. Xu, C.-H. Ng, P. P. C. Lee, "Efficient hybrid inline and out-of-line deduplication for backup storage", ACM Transactions on Storage, 2014 (DOI 10.1145/2641572) | crossref |
| 19 | ChunkStash | 2010 | B. K. Debnath, S. Sengupta, J. Li, "Chunkstash: speeding up inline storage deduplication using flash memory", USENIX ATC, 2010 | confirmed |
| 20 | idedup | 2012 | S. Srinivasan et al., "idedup: Latency-aware, inline data deduplication for primary storage", FAST, 2012 | needs-verification (DOI уточнить) |
| 21 | Parallel CDC | 2019 | W. Xia et al., "Accelerating content-defined-chunking based data deduplication by exploiting parallelism", Future Generation Computer Systems, 2019 (DOI 10.1016/j.future.2019.02.008) | crossref |

## Исследовательская тема

| # | Тема | Год | Источник | Статус |
|---|------|-----|----------|--------|
| 22 | AI/ML-предсказание границ чанков | 2025+ | Готового первоисточника для дедупликации нет; смежное (NLP): "Is Semantic Chunking Worth the Computational Cost?", NAACL Findings, 2025 (DOI 10.18653/v1/2025.findings-naacl.114) | needs-verification (сырая тема; только для студента, готового к экспериментам; намеренно не декомпозирована на атомарные задачи) |

## Примечания

- **Исключено (до 2010):** Buzhash (1997), Winnowing (2003), Summary Vector (2008), Sparse Indexing (2009), Extreme Binning (2009).
- **Исключено (уже в библиотеке):** FastCDC (FastChunker), FSChunker, LeapCDC, RabinCDC, SeqCDC, SuperCDC, UltraCDC; AE/RAM доступны через cdc-chunkers, но не экспортированы — темы 1–2 текущего пула остаются (экспорт + интеграция + бенчи).
- **Исключено (SBC/FBC производные):** FBC, BFBC, Bytes Pair Frequency Occurrence.
- **Исключено (пост-оптимизация):** Ddelta, Edelta, MHD, SubChunk, SBC.
- **Gear** — пост-оптимизация Ddelta исключена, но сам Gear (чанкер из этой статьи) — валидная тема (обзор называет Gear+NC+AE лучшим выбором).
- **NC (Normalized Chunking)** — техника внутри FastCDC 2016; допустима только как атомарная задача «NC-слой поверх Gear/Rabin» (FastCDC — источник техники, не целевой алгоритм), не отдельная тема.
- **Распределённые/облачные схемы** — второй эшелон: естественное расширение при нехватке тем.
- **SBC-трек (marline)** — отдельный пакет заданий вне этого репо; стык CDC↔SBC — потенциальные курсовые.
