# Example binary: chunk file

**Задание:** `examples/chunk_file.rs` — CLI-пример: читает файл, нарезает выбранным чанкером, печатает границы и размеры чанков.

**DoD:**
- запуск: `cargo run --example chunk_file -- --chunker <name> <file>`;
- вывод: список (offset, length) чанков + суммарная статистика;
- smoke-тест в CI;
- совместим с `--chunker` (issue 02) и конфигом min/avg/max (issue 03).
