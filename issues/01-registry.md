# Реестр чанкеров по имени (ChunkerRegistry)

**Приоритет:** P0 (blocking) · **Этап:** Stage A · **Зависит от:** —

**Задание:** централлизованный реестр доступных чанкеров: `ChunkerRegistry::get("gear") -> Box<dyn Chunker>`, ошибка `UnknownChunker` на неизвестное имя, список имён `ChunkerRegistry::list()`.

**DoD:**
- реестр заполняется из `src/chunkers/mod.rs` (единая точка регистрации);
- метод `get(&str)` возвращает существующий тип-обёртку `ChunkerRef` — в chunkfs это wrapper над `dyn Chunker` (`Rc<RefCell<dyn Chunker>>` в однопоточном варианте, `Arc<Mutex<dyn Chunker>>` в многопоточном; взять как в `src/lib.rs`);
- ошибка `UnknownChunker` на неизвестное имя;
- unit-тесты: известные имена, неизвестное имя, регистрация дубликата;
- все существующие чанкеры доступны по имени; соответствие имени в реестре и структуры: `fast`→FastChunker (FastCDC v2020), `fixed`→FSChunker (фиксированный размер), `leap`→LeapChunker, `rabin`→RabinChunker, `seq`→SeqChunker, `super`→SuperChunker, `ultra`→UltraChunker.
