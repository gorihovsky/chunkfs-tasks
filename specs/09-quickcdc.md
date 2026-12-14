# QuickCDC

**Приоритет:** P2 (optional) · **Этап:** — · **Зависимости:** issues P0; для «Дизайна эксперимента» — issues 11/09; нужен baseline Stage A (FastCDC/Gear).

**Источник:** Z. Xu, W. Zhang, "QuickCDC: A quick content defined chunking algorithm based on jumping and dynamically adjusting mask bits", 2021 IEEE ISPA/BDCloud/SocialCom/SustainCom (DOI 10.1109/ispa-bdcloud-socialcom-sustaincom52081.2021.00049).

**Материалы:**
- Первоисточник (см. выше).
- Смежное: Speculative Jump (IEEE TPDS 2023), FastCDC/NC (маски).

**Встроить алгоритм:** QuickCDC-чанкер в `src/chunkers/quickcdc.rs`: прыжки (jump) по входу + динамическая подстройка маски по расстоянию до ожидаемой границы; параметры jump/mask вынесены в конфиг (serde) + тесты на некорректные значения.

**Выполнить улучшение:** тест эквивалентности: при отключённых прыжках границы совпадают с базовым BSW; метрика доли пропущенных байтов и её влияние на throughput/размеры.

**Дизайн эксперимента:** (1) датасеты — random / repetitive / incremental / реальные; (2) базлайны — FastCDC (v2020), Gear, RabinCDC; (3) метрики — throughput, avg/SD, dedup ratio, доля пропущенных байтов; (4) sweep по агрессивности прыжков; (5) CSV-отчёт + вывод: цена скорости в качестве границ.
