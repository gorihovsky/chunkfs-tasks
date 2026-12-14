# Реестр чанкеров по имени (ChunkerRegistry)

**Задание:** централлизованный реестр доступных чанкеров: `ChunkerRegistry::get("gear") -> Box<dyn Chunker>`, ошибка `UnknownChunker` на неизвестное имя, список имён `ChunkerRegistry::list()`.

**DoD:**
- реестр заполняется из `src/chunkers/mod.rs` (единая точка регистрации);
- метод `get(&str)` возвращает `Result<ChunkerRef, Error>`;
- unit-тесты: известные имена, неизвестное имя, регистрация дубликата;
- все существующие чанкеры доступны по имени (fast, fixed, leap, rabin, seq, super, ultra).
