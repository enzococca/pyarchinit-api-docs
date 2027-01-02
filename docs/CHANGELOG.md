# PyArchInit API Documentation — Changelog

> Registro delle modifiche alla documentazione API generata automaticamente
> da `pyarchinit-code_dev/`.
>
> Format: bilingue IT/EN. Le date sono ISO 8601.

---

## [5.34.3-alpha] — 2027-01-02

### Italiano

**s3dgraphy dev260, componenti dei muri, siti a saggi** — branch `Stratigraph_00001`, commit `d4ab6868`.

- `modules.s3dgraphy.components` (nuovo): `is_component` e `unit_of_components` riconoscono laterizi, pietra e legante di un muro (`COMP`, `serCOMP`, `COMPD`, `serCOMPD`). Seguono la loro unità e non fanno schede.
- `modules.stratigraph.room_sync.three_way`: il concetto di una parola in conflitto, o cambiata solo nella stanza, non viene inviato.
- `modules.s3dgraphy.em_export`: il file di un sito a saggi si riconosce anche dal luogo «sito».

### English

New `modules.s3dgraphy.components`: the components of a wall follow their unit and make no record. `three_way` no longer sends the concept of a word in conflict. A multi-trench file is recognised from its site place too.

---

## [5.34.2-alpha] — 2026-12-30

### Italiano

**Scheda US: conta solo l'unità tipo** — branch `Stratigraph_00001`, commit `6d0ae28b`.

- `modules.utility.us_form_by_type`: `show_for_unit_type` decide solo dal tipo; con `with_values=True` mostra anche ciò che è nascosto ma contiene un valore (pulsante «Ci sono altri dati: mostra»). `tidy_layouts` dà lo scorrimento alle linguette alte e impedisce alla rotella di cambiare le tendine.

### English

`show_for_unit_type` follows the unit type alone; `with_values=True` also shows hidden parts that hold a value. `tidy_layouts` makes tall tabs scroll and keeps the wheel from changing combo boxes.

---

## [5.34.1-alpha] — 2026-12-30

### Italiano

**Scheda US secondo l'unità, misure scrivibili, quote dal DEM** — branch `Stratigraph_00001`, commit `9f5860ad`.

- `modules.utility.us_form_by_type`: `show_for_unit_type` mostra solo i dati che riguardano l'unità tipo; quello che contiene un valore resta visibile. `set_up_measures` e `MeasureValidator` rendono scrivibili le misure, con punto o virgola.
- `modules.utility.us_form_texts`: titoli delle linguette e pulsanti in 11 lingue.
- `modules.utility.us_elevations`: `gis_elevations` legge quota minima e massima dai punti dell'unità.
- `modules.gis.dem_elevations`: `find_points` e `write_elevations` riempiono i punti senza quota da un DEM; `fill_new_points` la dà ai punti che si disegnano. Finestra in `gui.dem_elevations_dialog`, dalla scheda US, dal menu e dalla barra.

### English

The SU form follows the unit type (`us_form_by_type.show_for_unit_type`); measures can be typed in; tab titles and buttons in 11 languages (`us_form_texts`). `us_elevations.gis_elevations` reads the min and max elevation from the unit's points. `modules.gis.dem_elevations` fills points without elevation from a DEM, and newly drawn ones on request (window: `gui.dem_elevations_dialog`).

---

## [5.34.0-alpha] — 2026-12-30

### Italiano

**Stanze con s3dgraphy dev254, rapporti nella lingua del sito** — branch `Stratigraph_00001`, commit `5f9cda8f`.

- `modules.s3dgraphy.em_export`: `_declare_language` scrive la lingua delle schede sullo studio.
- `modules.s3dgraphy.sync.graph_ingestor`: `_in_the_language_of_the_site` riscrive i rapporti nella lingua della scheda, del sito o del file (prima tornavano in italiano); `_fit_checklist` rimette la documentazione com'è scritta, in 11 lingue.
- `modules.stratigraph.room_records`: `keeps_records_in_data` riconosce le stanze riempite prima della 5.34, che restano nella loro forma. Nelle stanze nuove le colonne della scheda sono nodi e archi.
- Tolti `room_client.deliver_site`, `modules.s3dgraphy.room.us_ops` e `modules.s3dgraphy.room.site_rows`.
- Vocabolario d'esempio: la lista ceramica 11.6 contiene le classi.

Chi lavora nella stessa stanza deve usare la stessa versione.

### English

Rooms with s3dgraphy dev254; relations keep the language of the site when an em.json or a room is read back (`_declare_language`, `_in_the_language_of_the_site`), instead of turning Italian. Documentation ticks and references come back as written in 11 languages. New rooms hold the record's columns as nodes and edges; rooms filled earlier are recognised (`keeps_records_in_data`) and keep their form. Removed: `room_client.deliver_site`, `room.us_ops`, `room.site_rows`. Example pottery list 11.6 holds classes. Everyone in the same room must use the same version.

---

## [5.33.5-alpha] — 2026-12-29

### Italiano

**«Importa da SKOS»** — branch `Stratigraph_00001`, commit `fa0b4ceb`: le voci ritirate dal vocabolario pubblicato (`owl:deprecated`) non si propongono più; aggiunta la scheda UT (liste 12.1–12.7). Nella scheda Thesaurus c'è il nome della lista 12.7, che mancava.

### English

"Import from SKOS" skips entries withdrawn from the published vocabulary (`owl:deprecated`) and covers the UT sheet (lists 12.1–12.7). The Thesaurus form now names list 12.7.

---

## [5.33.4-alpha] — 2026-12-23

### Italiano

**Vocabolario d'esempio** — branch `Stratigraph_00001`, commit `4162efdf`: tolto «Strato di crollo» da US 2.4, perché in 2.3 c'è «Crollo».

### English

Example vocabulary: "Collapse layer" removed from US list 2.4; "Collapse" is in list 2.3.

---

## [5.33.3-alpha] — 2026-12-23

### Italiano

**Scheda TMA: foto dalla 10.8, disegni dalla 10.9; vocabolario d'esempio** — branch `Stratigraph_00001`, commit `6d46135c`. `Tma.setup_documentation_delegates` legge le due liste giuste, con ripiego sulla 10.9 per chi ha riempito solo quella. `Thesaurus.list_names()`: nomi di 10.8 (tipo foto) e 10.9 (tipo disegno) ripristinati. Vocabolario d'esempio: voci US da 2.3 a 2.4, 2.7 completata, tipi di tomba in 7.4, 10.5 = nomi di scavo (dati del progetto).

### English

TMA form: photo types from list 10.8, drawing types from 10.9, with a fallback for projects that filled only 10.9. Example vocabulary corrections; list 10.5 holds excavation names.

---

## [5.33.2-alpha] — 2026-12-23

### Italiano

**Vocabolario d'esempio: voci nella lista giusta** — branch `Stratigraph_00001`, commit `c8e81aa4`. Tolti i «Reperto …» da US 2.3; cavi, materiali eterogenei ed elemento in cemento in 2.4; grumi di manganese in 2.15; classi ceramiche in 3.2; `Thesaurus.list_names()`: scambiati i nomi di TMA 10.8 (tipo disegno) e 10.9 (tipo foto). Nessun effetto sui thesaurus dei progetti.

### English

Example vocabulary entries moved to the right lists; names of TMA lists 10.8 and 10.9 swapped. Project thesauri are untouched.

---

## [5.33.1-alpha] — 2026-12-23

### Italiano

**Scheda Thesaurus: tolta la ricerca automatica su vast-lab.org** — branch `Stratigraph_00001`, commit `bacfc4d5`. Tolto `find_text` da `tabs/Thesaurus.py`: il sito risponde «403 Forbidden» alle richieste del plugin.

### English

Thesaurus form: removed the automatic vast-lab.org lookup (`find_text`), which now fails with "403 Forbidden".

---

## [5.33.0-alpha] — 2026-12-23

### Italiano

**«Importa da SKOS» nella scheda Thesaurus** — branch `Stratigraph_00001`, commit `a098d43e`.

- **`modules/db/skos_import.py`** (nuovo) — `read_lists(text)` → `SkosList`/`SkosConcept`; `plan(skos_list, rows, languages)` → `Proposal` con stato `new`, `translation`, `different`, `ambiguous`, `present` (non scrive niente); `apply(manager, proposals)` → `(aggiunte, sostituite)`, in una transazione, con il contatore PostgreSQL in pari.
- **`modules/utility/turtle_reader.py`** (nuovo) — `read_turtle(text, base="")`, `Literal`, `Iri`, `TurtleError`; nessuna dipendenza nuova, niente nodi anonimi né collezioni.
- **`gui/thesaurus_skos_dialog.py`** (nuovo) — `ThesaurusSkosDialog`, `download(url)` con la rete e il proxy di QGIS.
- **`tabs/Thesaurus.py`** — `list_names()` (nomi delle liste, prima dentro `charge_n_sigla`), `on_pushButton_import_skos_pressed`.
- Vocabolario d'esempio: la sigla «%» della lista 3.10 è ora `PCT`.
- Test: `test_skos_import.py` (SQLite e PostgreSQL).

### English

New "Import from SKOS" in the Thesaurus form: brings the pyArchInit lists published in `ExtendedMatrix/vocabularies` into the project thesaurus, with list and language choice and a preview; only selected and confirmed entries are written, in one transaction.

---

## [5.32.0-alpha] — 2026-12-23

### Italiano

**Il thesaurus è del progetto: ripiego fra lingue e «Aggiungi traduzione»** — branch `Stratigraph_00001`, commit `c9367320`.

- **`modules/db/thesaurus_lookup.py`** (nuovo) — `dropdown_rows(rows, lingua, dedupe=None)`, `fallback_rows(native, others, wanted)`, `translations(row, rows)`, `fallback_language(text, tables=None)`.
- **`modules/db/thesaurus_example.py`** (nuovo) — `catalogue()`, `concept_keys(...)`, `suggestion(...)`, `entries_missing_in(rows)`; script `fill_example_thesaurus.py`, `remove_example_thesaurus.py`.
- **`modules/utility/thesaurus_fallback_view.py`** (`mark_form`, `mark_combo`, `FallbackDelegate`), **`thesaurus_messages.py`** (`th_text`), **`gui/thesaurus_translation_dialog.py`** (`ThesaurusTranslationDialog`).
- **`pyarchinit_db_manager.py`** — `thesaurus_rows(nome_tabella, tipologia_sigla=None, parent_sigla=None)`; `query_bool` e `query_thesaurus_batch` restituiscono anche le voci di ripiego.
- **Tolti** dai due updater: `update_forms_thesaurus`, `update_ut_thesaurus`, `update_site_management_thesaurus`, `update_fauna_thesaurus`, `update_pottery_thesaurus`; da `forms_thesaurus`: `present_lists`, `missing_entries`, `PRESENT_SQL`. Il plugin non scrive più voci nel thesaurus.
- Test: suite 4030 passati, nessun fallimento nuovo.

### English

The thesaurus belongs to the project: the database updaters no longer write entries, new databases start empty and the example vocabulary (11 languages) lives only in the example database. Drop-downs also show entries that exist only in another language; new "Add translation" dialog.

---

## [5.31.0-alpha] — 2026-12-21

### Italiano

**I messaggi della gestione cantiere in 11 lingue** — branch `Stratigraph_00001`, commit `28a61593`.

- **`modules/utility/site_management_messages.py`** (nuovo) — `MESSAGES` (81 voci × 11 lingue), `sm_text(lang, key, **values)`; usato da `tabs/Presenze.py`, `Personale.py`, `Budget.py`, `Attrezzature.py`, `Cantiere.py`.
- **`modules/utility/pyarchinit_dem_visualizer.py`** — `GROUP_NAMES`, `group_name_for(lang)`, `find_computo_group(root, name)`; tolte `GROUP_NAME_IT` e `GROUP_NAME_EN`.
- Il motivo di un caricamento fallito ora si mostra (`on_pushButton_connect_pressed` delle quattro schede).
- Test: `test_site_management_messages.py` (60); suite 3964 passati, nessun fallimento nuovo.

### English

One 11-language message catalogue for the five site-management forms; the DEM layer group is named in the user's language, reusing a group already in the project; load failures are now shown.

---

## [5.30.0-alpha] — 2026-12-21

### Italiano

**Il thesaurus delle schede in 11 lingue, ore e costo in Presenze** — branch `Stratigraph_00001`, commit `318756b7`.

- **`modules/db/forms_thesaurus.py`** (nuovo) — `LANGUAGES`, `entries(languages=None)`, `present_lists(rows)`, `missing_entries(present, all_entries=None)`, `PRESENT_SQL`; dati in `modules/db/thesaurus_data/forms_<lingua>.json` (796 voci × 11 lingue).
- **`modules/db/sqlite_db_updater.py`** — `SQLiteDBUpdater.update_forms_thesaurus()`, `_forms_thesaurus_missing()`; **`postgres_db_updater.py`** — `PostgresDbUpdater.update_forms_thesaurus()`.
- **`modules/db/pyarchinit_db_manager.py`** — `thesaurus_lingua_prefix(lingua)`, `thesaurus_lingua_condition(column, lingua)`, `dedupe_thesaurus_rows(rows, lingua)`; `query_bool` e `query_thesaurus_batch` confrontano la lingua per le prime due lettere.
- **`tabs/Presenze.py`** — `ore_da_orari`, `costo_da_tariffe`; pulsanti rapidi su un record nuovo. **`pyarchinitPlugin.py`** — `CANTIERE_ACTION_NAMES`, `cantiere_action_names(lang=None)`. Dizionari delle etichette in 11 lingue in `tabs/Cantiere.py`, `Budget.py`, `Personale.py`, `Attrezzature.py`, `DemPlotDialogs.py`.
- `sql/add_fauna_thesaurus_complete.sql` rigenerato dai dati (le righe straniere erano disallineate dal 13.11).
- Test: 5 file nuovi; suite 3904 passati, nessun fallimento nuovo.

### English

The forms' controlled vocabulary (796 entries) in all 11 languages, added to existing SQLite and PostgreSQL databases only for lists a language lacks; thesaurus lookups match any spelling of a language; Presenze computes hours and cost; site-management labels and toolbar names in 11 languages.

---

## [5.29.0-alpha] — 2026-12-21

### Italiano

**Il polacco come le altre lingue, thesaurus del cantiere su PostgreSQL** — branch `Stratigraph_00001`, commit `fe4ac962`.

- **`modules/db/site_management_thesaurus.py`** (nuovo) — `SITE_MANAGEMENT_THESAURUS`, 484 voci 14.1–14.7 in 11 lingue, fonte unica per i due updater.
- **`modules/db/ut_thesaurus.py`** (nuovo) — `UT_THESAURUS`, 374 voci 12.1–12.7 in 11 lingue (aggiunte pl_PL, ro_RO, pt_PT, el_GR).
- **`modules/db/sqlite_db_updater.py`** — `SQLiteDBUpdater._seed_thesaurus(entries)`, `SQLiteDBUpdater.ut_thesaurus_language_missing()`; tolte le uscite «già abbastanza voci». **`postgres_db_updater.py`** — `PostgresDbUpdater._seed_thesaurus(entries)` (un solo `INSERT … SELECT … WHERE NOT EXISTS`, contatore rimesso in pari); corretto `_execute_sql` chiamato con un dict (le voci 14.x non entravano mai).
- **`modules/utility/tutorials_registry.py`** (nuovo) — `TUTORIALS`: elenco unico dei tutorial (11 lingue × 38), usato da `TutorialViewerDialog.TUTORIALS_METADATA` e dal pannello laterale.
- **`tabs/Thesaurus.py`** — `is_tma_table()`, `TMA_HIERARCHY_LEVELS`, `_tma_parent_from_combo`, `_clear_parent_selections`; `code_descriptions` in 11 lingue per tutti i 163 codici.
- **`tabs/Fauna.py`** (lingue ro, pt, el, pl), **`tabs/Cantiere.py`** (colori del PDF con `IN_USE_TERMS` / `MAINTENANCE_TERMS` / `DECOMMISSIONED_TERMS`).
- s3dgraphy resta `1.6.0.dev197`: la dev219 (stratigraph-server) dà ai grafi di un sito uno slug e toglie `inclusi`, `attivita`, `struttura` dalla mappatura US; si aspetta il mapping pyArchInit.
- Test: 4 file nuovi; suite 3868 passati, nessun fallimento nuovo.

### English

Polish now behaves like every other language (thesaurus code names in 11 languages, UT values in pl/ro/pt/el, Fauna lookups); the site-management thesaurus finally reaches PostgreSQL from a single shared source; one tutorial registry for viewer and side panel; TMA hierarchy in the Thesaurus form; s3dgraphy kept at dev197 pending the pyArchInit mapping.

---

## [5.28.0-alpha] — 2026-12-21

### Italiano

**Nove difetti delle schede trovati scrivendo il dizionario dei campi** — branch `Stratigraph_00001`, commit `c84dce11`.

- **`tabs/Inv_Materiali.py`** — `TABLE_FIELDS` e `set_LIST_REC_TEMP` con `schedatore`, `date_scheda`, `punto_rinv`, `negativo_photo`, `diapositiva`; nuovi `_set_date_scheda`, `_get_date_scheda`, `_list_field_value`, `_empty_scheda_fields`.
- **`tabs/UT.py`** — `_lingua_prefix`, `thesaurus_rows_for_language`: il thesaurus 12.x vale con ogni variante della lingua.
- **`tabs/Tma.py`** — `nsc` conservato; colonne di audit compilate; `check_for_duplicate` confronta testo con testo (PostgreSQL).
- **`modules/db/sqlite_db_updater.py`** — `fauna_us_link_statements(with_us_uuid=True, with_id_us=True)`, `fauna_has_cascade_fk(conn)`, `SQLiteDBUpdater.backfill_fauna_us_link`; **`postgres_db_updater.py`** — `PostgresDbUpdater.backfill_fauna_us_link`; colonna `fauna_table.us_uuid` (struttura, entità `FAUNA`, updater, modelli, SQL).
- **`tabs/Fauna.py`** — `scegli_us_collegata(form, scelta, salvata, candidate)`, `us_collegata`, `_fauna_cascade_fk`.
- **`tabs/Deteta.py`** — `on_pushButton_m_1…7_pressed` (Kimmerle 2008, maschi).
- **`tabs/Cantiere.py`, `tabs/Presenze.py`, `tabs/Attrezzature.py`** — insiemi dei termini con i predefiniti 14.3/14.5; «Registra Oggi» dal thesaurus.
- **`tabs/Thesaurus.py`** — nomi dei codici Individui 8.1–8.5, 801.801. **`modules/utility/pyarchinit_exp_USsheet_pdf.py`** — campioni stampati secondo l'etichetta della scheda.
- Test: 7 file nuovi; suite 3795 passati, nessun fallimento nuovo.

### English

Nine form fixes (finds, UT, TMA, Fauna, age at death, site management, individual thesaurus names, US PDF samples). Only schema change: `fauna_table.us_uuid`, added on first connection and backfilled where unambiguous; `id_us` is never written under an `ON DELETE CASCADE` foreign key.

---

## [5.21.0-alpha] — 2026-12-05

### Italiano

**PCSS «LLM as a service» fra i fornitori AI** — branch `Stratigraph_00001`, commit `6d577af1`.

- **`modules/utility/llm_providers.py`** — `LLMProvider.PCSS` (`"pcss"`) con `PROVIDER_DEFAULTS[PCSS]` (`base_url="https://llm.hpc.psnc.pl/v1"`, chiave richiesta, ripiego `bielik:11b`, `llama3:70b`); nuove `uses_own_endpoint(provider)` e `LLMConfig.uses_own_endpoint` (tutti tranne OpenAI e Anthropic); `_compatible_models(api_key, base_url, timeout, embeddings=False)` legge `/models` di un servizio OpenAI-compatibile; `cloud_vision_capable` riconosce i modelli PCSS che leggono immagini dal nome; `discover_embedding_models`, `build_embeddings` ed `embeddings_signature` usano i modelli di embedding di PCSS; chiave in `pcss_api_key.txt`.
- **`modules/utility/llm_selector_widget.py`** — voce «PCSS – LLM as a service (Cloud)».
- **`tabs/US_USM.py`** — le tre catene `ChatOpenAI` passano `base_url` secondo `uses_own_endpoint` invece che solo ai locali.
- Test: `tests/utility/test_llm_pcss.py` (7 nuovi); 413 test sui file toccati passati.

### English

New OpenAI-compatible cloud provider `LLMProvider.PCSS` (PCSS LiteLLM, `https://llm.hpc.psnc.pl/v1`) with model discovery from `/v1/models`, PCSS embeddings for RAG, and `LLMConfig.uses_own_endpoint`, which now decides when hand-built `ChatOpenAI` chains get a `base_url`, so non-OpenAI cloud keys never reach api.openai.com.

---

## [v4.9.21] — 2026-10-28

### Italiano

**Cambria: i quattro file si installano da soli (issue #667)** — pyarchinit tag `v4.9.21` (solo master), commit `e8e490f1`.

- **`modules/utility/font_install.py`** (nuovo su master, uguale a quello di dev) — `REQUIRED`, `CAMBRIA`, `user_fonts_dir(system=None)`, `cambria_installed(fonts_dir)`, `install_cambria(source_dir, fonts_dir, zip_path=None)`.
- **`__init__.py`** — `FontManager.install_fonts()` copia i quattro file (`Cambria.ttc`, `cambriab.ttf`, `cambriai.ttf`, `cambriaz.ttf`) nei font dell'utente da `~/pyarchinit/bin` o da `resources/dbfiles/cambria.zip`, l'avviso solo se la copia non riesce; nuovo `FontManager.add_font_dirs_to_reportlab()` (aggiunge `~/pyarchinit/bin` e i font dell'utente a `reportlab.rl_config.TTFSearchPath`), chiamato in `classFactory` prima dell'import del plugin.

### English

On master the four Cambria files now install themselves into the user's fonts folder (macOS, Linux) and `~/pyarchinit/bin` joins ReportLab's font search path: a missing `cambriai.ttf` no longer stops the plugin from loading.

---

## [v4.9.20] — 2026-10-28

### Italiano

**macOS: dipendenze compatibili e plugin senza QtWebKit (issue #667)** — pyarchinit tag `v4.9.20` (solo master), commit `be54ebe9`.

- **`modules/utility/pip_pins.py`** (nuovo) — `DB_STACK`, `pinned_lines(requirements_path, version=None, only=None)`, `constraints_file(requirements_path, version=None, workdir=None, only=None)`, `constraint_sets(requirements_path, version=None, workdir=None)` (prima tutte le versioni fissate, poi solo il database), `prune_stale_dists(ext_dir)` (tiene il dist-info più recente, a parità di data la versione più alta).
- **`modules/utility/qt_webkit_fallback.py`** (nuovo) — `fallback_module()` (QWebView su QTextBrowser: `load`, `setHtml(html, baseUrl=None)`, proprietà `url` dei .ui), `only_for_pyarchinit(probe=...)` (solo durante l'import del plugin).
- **`__init__.py`** — `PackageManager.install` su macOS passa i vincoli a ogni `pip --target` e pulisce i dist-info; `classFactory` importa il plugin dentro `only_for_pyarchinit()`.

### English

On macOS, pip --target resolved every dependency again and SQLAlchemy-Utils / GeoAlchemy2 pulled SQLAlchemy 2.x over 1.4.27: installs now use the pinned versions as constraints (DB stack only as fallback) and prune stale dist-info folders. QGIS builds without QtWebKit get a QTextBrowser-based QWebView while pyArchInit is imported.

---

## [spatialite-qgis344-5.13.140 / v4.9.19] — 2026-10-27

### Italiano

**QGIS 3.44 per macOS: Spatialite dal QGIS che gira, plugin che si carica e installa su master** — pyarchinit tag `spatialite-qgis344-5.13.140-alpha` (dev, commit `0917782c`) e `v4.9.19` (master, commit `e8d344d0`).

- **`modules/utility/spatialite_loader.py`** (nuovo, dev e master) — `spatialite_candidates(system=None, prefix=None, executable=None, app_roots=APP_ROOTS, mac_extra_dirs=MAC_EXTRA_DIRS, linux_dirs=LINUX_DIRS)` (macOS: prima il QGIS che gira, `Contents/Frameworks` del 3.44 e `Contents/MacOS/lib` dei vecchi, poi gli altri QGIS, Homebrew/MacPorts, il nome nudo; mai `libspatialite`), `load_spatialite(dbapi_conn, candidates=None)` (ricorda l'ultimo buono; `sqlite3.OperationalError` con i percorsi provati).
- **dev** — lo usano `Pyarchinit_db_management.load_spatialite`, `database_sync`, `pyarchinit_db_update`, la configurazione, `response_sql`, l'import da QField, le viste della scheda US; `Gis_Time_controller` senza pip all'import, dottoxml col Python di QGIS (`python_env.pip_interpreter`).
- **master** — `modules/utility/mac_python.py` (nuovo): `mac_python_candidates(prefix=None, executable=None, app_roots=APP_ROOTS, extra_macos_dirs=())`, `same_python(candidates, timeout=20)`; `PackageManager.install` li usa, Pillow su macOS in `ext_libs`; tolto `from future import standard_library` da `tabs/networkaccessmanager.py`.
- Suite dev sul QGIS 3.44.15: **2570 passati** (+13); 35 falliti e 16 errori uguali al commit di prima (ambiente).

### English

On the QGIS 3.44 macOS bundle SpatiaLite is `Contents/Frameworks/mod_spatialite.so`: a new shared loader finds it in the running QGIS first (dev and master). Master also loads again (no `future` import), installs its dependencies with the 3.44 `Contents/MacOS/python` launcher (same Python version only) and never touches QGIS's bundled Pillow.

---

## [font-qgis-mac-5.13.139] — 2026-10-27

### Italiano

**Installazione su Mac: ogni QGIS e Cambria che si installa da solo** — pyarchinit tag `font-qgis-mac-5.13.139-alpha` (solo dev), commit `e8fffa72`.

- **`modules/utility/python_env.py`** — `mac_qgis_apps(roots=("/Applications", "~/Applications"))`, `with_qgis_apps(paths, apps)`, `mac_fallback_pythons(apps, version=None)` (prima il lanciatore `Contents/MacOS/python` di QGIS 4).
- **`modules/utility/font_install.py`** (nuovo) — `REQUIRED`, `CAMBRIA`, `user_fonts_dir(system=None)`, `cambria_installed(fonts_dir)`, `install_cambria(source_dir, fonts_dir, zip_path=None)` (nomi esatti di ReportLab, copia atomica, mai un'eccezione).
- **`__init__.py`** — `QGIS_PATHS` esteso con ogni QGIS trovato; `FontManager.install_fonts` copia Cambria a ogni avvio (solo quello che manca), avviso solo se non riesce.
- **`modules/utility/pyarchinit_folder_installation.py`** — `rscripts.zip` e `cambria.zip` non si riestraggono più a ogni avvio.
- Suite: **2615 passati, 3 skip, 1 xfail, 0 falliti** (+14 test).

### English

macOS installer finds any QGIS app (every QGIS 4 version, also in ~/Applications); Cambria installs itself into the user fonts folder with ReportLab's exact names and atomic copies; no more re-extraction of R scripts and fonts at every start. Tests: 2615 passed (+14).

---

## [numpy-qgis-5.13.138] — 2026-10-26

### Italiano

**Le librerie installate rispettano il numpy di QGIS (issue #666)** — pyarchinit tag `numpy-qgis-5.13.138-alpha` (solo dev), commit `58574708`.

- **`modules/utility/python_env.py`** — `host_numpy_version(ext_dir, path=None)`, `numpy_constraint_args(ext_dir, path=None, workdir=None)` (`--constraint` con `numpy==<QGIS>`, file `mkstemp`, `[]` se non scrivibile), `needs_newer_numpy(ext_dir, numpy_version)` (una distribuzione per nome, la più recente), `numpy_repairs(requirements_path, ext_dir, path=None)` (righe col marcatore giusto, una volta per numpy: `ATTEMPTS`), `note_numpy_attempt`, `prune_stale_dists(ext_dir)`, `drop_ext_numpy(ext_dir, path=None)`.
- **`__init__.py`** — `PackageManager.install` col vincolo (anche `--user`), pulizia dopo pip, tentativo registrato; `get_missing_packages` aggiunge le riparazioni; `Worker.install_packages` non si ferma su un pacchetto che fallisce.
- Suite: **2601 passati, 3 skip, 1 xfail, 0 falliti** (+10 test).

### English

Every pip install into `ext_libs` is constrained to QGIS's numpy, so pip no longer picks pandas 3.1 (numpy >= 2.0.2) on QGIS 3.40 with numpy 1.26.4; incompatible `ext_libs` packages are reinstalled once per host numpy at startup (also the reverse case on QGIS 4); stale dist-infos and the numpy copy are pruned after installs. Tests: 2601 passed (+10).

---

## [pg-spento-5.13.137] — 2026-10-19

### Italiano

**Un PostgreSQL che non risponde non tiene più QGIS fermo** — pyarchinit tag `pg-spento-5.13.137-alpha` (solo dev), commit `6da3f902`.

- **`modules/db/pyarchinit_db_manager.py`** — `_pg_connect_timeout(conn_str) -> int` (`PGCONNECT_TIMEOUT`, poi `connect_timeout` nella stringa, poi 10); `Pyarchinit_db_management.connection()` per PostgreSQL crea `metadata` e `Session`, poi prova la connessione (`with self.engine.connect(): pass`) **prima** di `check_and_update_postgres_db`: con un server che non risponde torna False dopo un tentativo solo (prima: un tentativo per ogni controllo dell'aggiornamento, senza tempo massimo).
- **`pyarchinitPlugin.py`** — le sei voci Extended Matrix (`_run_em_export`, `_run_em_sections`, `_run_em_project`, `_run_em_import`, `_run_em_matrix_view`, `_run_room_delivery`) si fermano se `connection()` torna False.
- **`gui/rapporti_check_dialog.py`** — `RapportiCheckPanel`: niente letture alla costruzione; alla prima apertura della scheda (`showEvent` → `QTimer.singleShot`) «Leggo i siti…» e cursore d'attesa; `btnRiprova` (nascosto senza database); `select_sito` legge solo se non ha mai letto. Chiave `m_loading_sites` in `rapporti_check._L` (sei lingue).
- Suite: **2591 passati, 2 skip, 1 xfail, 0 falliti** (+11 test).

### English

An unreachable PostgreSQL server no longer freezes QGIS: `connection()` probes the server before the schema updater (whose checks each opened a new connection with no timeout, over 14 minutes frozen with an unreachable host) with a 10 s connect timeout (raisable with `PGCONNECT_TIMEOUT` or `connect_timeout`), creating the session factory first so a shared manager whose first connection failed still saves once the server is back. Extended Matrix actions stop on a failed connection; the «Verifica rapporti» panel loads its sites lazily and retries only on «Riprova». Tests: 2591 passed (+11).

---

## [contatori-pg-5.13.136] — 2026-10-19

### Italiano

**Contatori di PostgreSQL in pari, pannello «Verifica rapporti», le cose minori dei disegni dal 3D** — pyarchinit tag `contatori-pg-5.13.136-alpha` (solo dev), commit `2085fbdd`.

- **`modules/utility/db_sequences.py`** (nuovo) — `column_sequence(conn, table, column) -> Optional[str]` (OWNED BY via `pg_get_serial_sequence`, o la sequenza da cui dipende il DEFAULT via `pg_depend`), `sync_sequence_state(conn, table, column) -> "moved" | "ok" | "failed"` (oltre il massimo, mai indietro, in un SAVEPOINT; una transazione propria se la connessione non ne ha), `sync_sequence(...) -> bool`; costanti `MOVED`, `IN_STEP`, `FAILED`. Su SQLite non fa niente.
- **`modules/utility/qfield_importer.py`** — `SEQUENCED_IDS`, `sync_id_sequences(conn, pairs) -> (spostati, indietro)` prima del commit e dopo le miniature; i contatori rimasti indietro finiscono negli avvisi.
- **`modules/s3dgraphy/sync/em_drawings_import.py`** — `write_drawings(..., after=None)` (callback nella stessa transazione), contatori in pari prima e dopo la scrittura con ripiego sugli id MAX + 1; `WriteResult.written_names`; `rilievo_text(locators, limit=250)`; messaggio di fermo per layer.
- **`modules/s3dgraphy/em_drawings.py`** — `unique_names(nomi, riservati=())`; `unit_drawing_names` con i nomi dei lati riservati; `_section_face` e il secondo tentativo solo coi vertici sul piano.
- **`modules/s3dgraphy/sync/em_sections.py`** — `line_lengths(lines, srid, epsg)`, `_kept_spans`, `_old_right`; nomi unici; sezioni rifatte al loro posto solo se libero; nota col punto A.
- **`gui/rapporti_check_dialog.py`** — `RapportiCheckPanel.lblStato`, `showEvent` che rilegge i siti; chiavi `m_no_database`, `m_db_unreadable` in `rapporti_check._L` (sei lingue).
- Suite: **2580 passati, 2 skip, 1 xfail, 0 falliti** (+43 test).

### English

PostgreSQL sequences are brought past the column maximum after hand-written ids (`db_sequences`, also for sequences referenced only by the column default): the QField import syncs the tables it writes, the 3D drawings import syncs gid and document sequences before and after writing (falling back to MAX+1 ids with a warning when the sequence can't be moved). The «Verifica rapporti» panel no longer opens a modal box without a database. Deferred minors of the 3D plans, elevations and sections fixed. Tests: 2580 passed (+43).

---

## [sezioni-3d-5.13.135] — 2026-10-18

### Italiano

**Sezioni lungo le linee dai modelli 3D** — pyarchinit tag `sezioni-3d-5.13.135-alpha` (solo dev), commit `fdd06337`.

- **`modules/s3dgraphy/em_drawings.py`** — `section_geometry(tri_map, a, b)` (piano verticale del tratto, `polygonize`, ritaglio a 0…|ab|, pieno dentro il contorno esterno), `section_line_geometry(tri_map, points)` (u continuo fra i tratti), `section_crosses(tri_map, points)` (modello aperto), `line_length(points)`; `is_derived_name` riconosce `3D-SEZ-…`.
- **`modules/s3dgraphy/sync/em_sections.py`** (nuovo) — `LINE_LAYER`, `SectionsError`, `SectionLine(gid, id_sezione, descr, area, points, tipo_doc, nome_doc)`, `SectionsResult.summary()`, `section_lines(db, sito) -> (lines, srid)`, `section_names(lines)`, `load_graph(db, sito)`, `section_units(graph, db, sito, *, search_dirs, resize_base)`, `run_sections(db, sito, *, gids, shift_z=None, search_dirs=(), resize_base="", lang=None, progress=None)`.
- **`modules/s3dgraphy/em_sections_dialog.py`** (nuovo) — `SectionsDialog(lines, units, georef, names, shift_z=None)`, `chosen() -> (gids, shift_z)`.
- **`modules/s3dgraphy/sync/em_drawings_import.py`** — `write_drawings(..., scope=None)`: senza `scope` sostituisce solo `3D-PLA`/`3D-PRO-…`, con un insieme solo quei nomi.
- **`pyarchinitPlugin.py`** — `actionEmSections` «Extended Matrix → Sezioni dai modelli 3D…», `_run_em_sections`.
- Suite: **2537 passati, 2 skip, 1 xfail, 0 falliti** (+26 test).

### English

New "Extended Matrix → Sezioni dai modelli 3D…" command: lines in `pyarchinit_sezioni` cut the units' 3D proxies along their vertical plane; each line becomes a section in `pyunitastratigrafiche_usm` (X along the line from its first point, Y elevation) with one «Sezione» document `3D-SEZ-<id_sezione>` sharing type/name with the polygons, the SU form and the line. Lines reprojected into the em.json CRS; re-cuts replace only their sections; renamed or emptied lines leave no orphans; skipped units report their reason. New modules `sync/em_sections`, `em_sections_dialog`. Tests: 2537 passed (+26).

---

## [geometrie-3d-5.13.134] — 2026-10-18

### Italiano

**Piante e prospetti dai modelli 3D all'import dell'em.json** — pyarchinit tag `geometrie-3d-5.13.134-alpha` (solo dev), commit `4b07a10e`.

- **`modules/s3dgraphy/glb_mesh.py`** (nuovo, numpy) — `read_triangles(source, *, max_triangles=200_000, max_file=100 MB) -> ndarray (n,3,3)`, `glb_info(source) -> GlbInfo(ok, triangles, reason, detail, ymin, ymax)` (solo il JSON), `GlbError(reason, detail)`, `REASONS`; nodi con matrici o TRS, TRIANGLES/STRIP/FAN; rifiuta Draco/meshopt/quantizzazione, accessori sparsi, buffer esterni.
- **`modules/s3dgraphy/em_drawings.py`** (nuovo, `QgsGeometry`) — `scene_from_gltf`, `Georef`/`georef_of(graph)`, `crs_kind(srid)`, `place(graph, georef, pts, shift_z)` (regola di `s3dgraphy.api.georeference_scene`), `plan_geometry`, `View`/`SITE_VIEWS`, `rose8`, `unit_view(code, plan, unit_c, site_c, xy=None)`, `view_geometry`, `depth`, `site_frame`, `lay_out`, `span_u`, `translated`; nomi `PLAN_NAME`, `side_name`, `unit_drawing_names`, `is_derived_name`; coppie della scheda `without_derived_pairs`, `with_derived_pairs`, `merge_derived_pairs`.
- **`modules/s3dgraphy/sync/em_drawings_import.py`** (nuovo) — `DrawingUnit`, `Choice`, `Scheda`, `CrsDecision`, `Drawing`, `WriteResult`; `plan_units`, `schede_of(db, sito, keys, graph=None)`, `default_choice`, `layer_srid`, `crs_decision`, `preview_line`, `status_text`, `compute_drawings`, `doc_types`, `write_drawings`, `unfilter_usm_view`, `run_drawings`.
- **`modules/s3dgraphy/em_drawings_dialog.py`** (nuovo) — `DrawingsDialog(units, choice, georef)`, `position_text`, `quote_text`.
- **`modules/s3dgraphy/s3dgraphy_dot_bridge.py`** — casella «Ricava piante e prospetti dai modelli 3D» e «Scegli…» nella tab Import; `_geom_plan`, `_on_choose_geom_3d`, `_import_drawings`; controllo del sistema prima di scrivere.
- **`modules/s3dgraphy/sync/graph_projector.py`**, **`graph_ingestor.py`** — le coppie ricavate fuori dall'export, conservate al reimport.
- **`modules/s3dgraphy/em_narrative_map.py`** — `drawings_from_db`: piante di tutte le unità dalla vista US, mai i prospetti ricavati; tolleranza sui disegni tenuti.
- Suite: **2511 passati, 2 skip, 1 xfail, 0 falliti** (+72 test).

### English

Opt-in derivation of GIS geometries from the units' 3D proxies when importing an EMStudio em.json: plans into `pyunitastratigrafiche` (em.json CRS, s3dgraphy georeferencing rule), N/E/S/W site elevations and per-unit elevations into `pyunitastratigrafiche_usm` in drawing coordinates, one Documentazione record per drawing with identical type/name on polygons and in the SU form list. CRS rule checked before any write; derived set replaced on re-import; em.json export unchanged; PostgreSQL gids left to the column default. New modules `glb_mesh`, `em_drawings`, `sync/em_drawings_import`, `em_drawings_dialog`. Tests: 2511 passed (+72).

---

## [narrativa-3d-rifiniture-5.13.133] — 2026-10-17

### Italiano

**Le rifiniture della scena 3D e il visore del singolo modello senza internet** — pyarchinit tag `narrativa-3d-rifiniture-5.13.133-alpha` (solo dev), commit `317fb79f` (tutorial `72508874`).

- **`modules/s3dgraphy/em_narrative_3d.py`** — nella pagina due blocchi: `script#pya-scena-3d-data` (metadati, `proxies: [{k, u}]`) e `script#pya-scena-3d-glb` (`{chiave: base64}`, letto solo quando la scena si apre e poi liberato); `build_scene` mette una volta sola lo stesso file citato da due risorse; `scene_view` conta fra i mancanti un file che non si apre (None se non resta niente); nello script: chi eredita la geometria entra nel periodo e nel capitolo, `distanza(raggio, fov, aspetto)` col campo più stretto, clic solo col tasto principale e un dito, «proxy non caricato», un raggio per fotogramma solo sulle mesh, tastiera (Tab, frecce, + e −, Esc) e `role="application"`.
- **`modules/s3dgraphy/em_narrative_views.py`** — schede con `role="tablist"`/`"tab"`/`aria-selected`/`aria-controls`, viste `role="tabpanel"` con `id="pya-vista-<chiave>"`; con più viste `aside#pya-map[data-pya-schede]` e mappa e scena alla stessa altezza.
- **`modules/s3dgraphy/em_narrative_html.py`** — nuovo `with_three_viewer(pagina, registro) -> str` (il pacchetto three.js nelle pagine con un modello GLB fra le fonti, una volta sola); il visore del pannello usa three.js (`visore3`, `chiudiVisore`: un contesto WebGL alla volta, liberato) e model-viewer da internet solo senza three.js; nuova parola `model_error`; `_voci_dei_titoli` dà ancore `pya-cap-N` uniche; `_json_script` scappa ogni «<».
- **`modules/s3dgraphy/em_narrative_map.py`** — `map_view` non mette più `firstEpoch` nei dati.
- **`modules/s3dgraphy/em_narrative.py`** — `_html_per_chi_legge` chiama `with_three_viewer`.
- Suite: **2439 passati, 2 skip, 1 xfail, 0 falliti** (+17 test).

### English

Follow-ups of the narrative 3D scene: heirs of a geometry in their period and chapter, framing with the narrower field of view, clicks only with the primary button and one pointer, "proxy not loaded" caption note, GLBs in a separate block parsed only when the scene opens, rAF-throttled mesh-only hover raycasts, unreadable files counted as missing, duplicate files embedded once, keyboard and ARIA roles, equal tab heights. The single-model viewer in the sources panel now uses the embedded three.js (`em_narrative_html.with_three_viewer`), so it works offline and frees its WebGL context. Unique chapter anchors; `_json_script` escapes every "<". Tests: 2439 passed (+17).

---

## [narrativa-3d-5.13.132] — 2026-10-17

### Italiano

**La scena 3D dei proxy nella narrativa: tutti i proxy delle unità nel pannello della mappa, il clic su un'unità che evidenzia il suo e rende trasparenti gli altri** — pyarchinit tag `narrativa-3d-5.13.132-alpha` (solo dev), commit `2f6d8619`.

- **`modules/s3dgraphy/em_narrative_views.py`** (nuovo) — `View(key, label, panel, css="", script="")`; `link_units(html, chapters, meta) -> str` (menzioni → `a.em-mention.pya-u[data-u][data-e]`, titoli → `h2.pya-cap[data-e][data-units]`, anche senza mappa); `inject_views(html, views, chapters, meta, lang=None) -> str` (pannello `aside#pya-map` a schede, selezione comune `PYA_SEL.select(epoca, unità, gruppo)` / `PYA_SEL.add(fn)`, evento `pya:tab`); `html_with_views(html, graph, conn_str, site, chapters, lang=None, *, resize_base="") -> str` (mappa e scena 3D, ognuna se il sito ce l'ha; sul telefono il pannello fermo ha lo sfondo pieno).
- **`modules/s3dgraphy/em_narrative_3d.py`** (nuovo) — `MAX_PROXY_FILE` (15 MB), `MAX_PROXY_FILES` (40 MB), `BUNDLE`; `SceneProxy(key, unit, locator, path="", size=0)`, `Scene(proxies, unit_proxies, names, epochs, missing, skipped)`; `scene_proxies(graph) -> Scene` (da `s3dgraphy.paradata_view.proxy_instances`; chi eredita la geometria punta al proxy del proprietario); `build_scene(graph, connection_url, resize_base="", *, max_file, budget) -> Scene`; `three_bundle() -> str`; `scene_view(scene, epoch_names_map, lang=None) -> Optional[View]` (id `pya-scena-3d*`, proxy in base64, disegno quando qualcosa cambia, messaggio senza WebGL, i proxy rimasti fuori nel suggerimento, un GLB illeggibile contato fra i «non caricati»).
- **`modules/s3dgraphy/em_narrative_map.py`** — nuovo `map_view(svg, boxes, meta, epoch_names_map, lang=None) -> View`; `inject_map` e `html_with_map` restano e passano da `inject_views`; lo script della mappa si registra in `PYA_SEL`.
- **`modules/s3dgraphy/em_project.py`** — `media_index(connection_url, resize_base="")` e `media_file_for(locator, index)` pubbliche.
- **`modules/s3dgraphy/em_narrative.py`** — `export_file` passa da `html_with_views` (`resize_base` da `media_base`).
- **`resources/js/pya_three_scene.min.js`** — three.js 0.186.1 (MIT, con la riga `@license`) con GLTFLoader e OrbitControls, `window.PYA_THREE`; rifatto da `scripts/build_three_bundle.sh`.
- Correzione: il CSS `.pya-u` delle «Unità del capitolo» (5.13.130) vale solo dentro `.pya-unita`.
- Suite: **2422 passati, 2 skip, 1 xfail, 0 falliti** (+28 test).

### English

The narrative HTML gets a 3D tab next to the map with all the units' proxies (from the library's `proxy_instances`, files from the database), three.js 0.186.1 embedded in the page. New `em_narrative_views` (tabbed panel, mention links without the map, shared `PYA_SEL` selection with epoch, unit and group) and `em_narrative_3d` (`scene_proxies`, `build_scene`, `scene_view`); `em_narrative_map.map_view`; `em_project.media_index`/`media_file_for` public. Tests: 2422 passed (+28).

---

## [progetto-em-5.13.131] — 2026-10-17

### Italiano

**«Esporta progetto EM per EMStudio…»: l'em.json in `EM/` con i media del database dove EMStudio li cerca** — pyarchinit tag `progetto-em-5.13.131-alpha` (solo dev), commit `cc4246ec` (tutorial `383855f9`).

- **`modules/s3dgraphy/em_project.py`** (nuovo) — `ProjectResult(path, copied, unchanged, kept, missing, outside, mismatched, bytes, backup, found, resources, warnings)` con `summary()`; `project_locators(doc) -> List[str]`; `project_path(locator) -> str` (un nome nudo va in `DosCo/`); `project_root_for(chosen, site) -> str`; `export_project(connection_url, site, dest_dir, *, work_dir=None, resize_base="", progress=None) -> ProjectResult` (l'albero standard di `s3dgraphy.project_tree`, copie con lo sha256 controllato, mai sovrascrivere un file diverso, l'em.json di prima in `.bak`, risorse contate con `s3dgraphy.resources.locate.resolve`).
- **`pyarchinitPlugin.py`** — voce di menu **Extended Matrix → Esporta progetto EM per EMStudio…** (`_run_em_project`).
- TempluMare: 106 media copiati con il disco attaccato (96 col disco staccato), sha256 tutti giusti, 107 delle 536 risorse trovate dal progetto.
- Suite: **2394 passati, 2 skip, 1 xfail, 0 falliti** (+8 test).

### English

New `em_project` module and the "Export EM project for EMStudio" menu entry: the site's em.json in `EM/` with every cited file the database knows copied into the library's standard EM project tree, never overwriting a different file, checked against the resource sha256 and counted with the library's resolver. Tests: 2394 passed (+8).

---

## [narrativa-media-5.13.130] — 2026-10-17

### Italiano

**I media della narrativa scelti dall'AI dopo il paragrafo che ne parla, con il visore 3D; le unità del capitolo raggruppate con i loro paradati; il «viene dopo» fra due US che non diventa più «copre»** — pyarchinit tag `narrativa-media-5.13.130-alpha` (solo dev), commit `e4781202` (tutorial `c664b24e`).

- **`modules/s3dgraphy/em_narrative_media.py`** (nuovo) — `MediaCandidate`, `MediaReport`; `media_kind(filename) -> Optional[str]` (3D, immagine, video; i PDF no, sono fonti); `chapter_key(chapter)` (àncora **e** titolo: due capitoli di TempluMare hanno la stessa àncora); `stored_choices(narrative, chapter)` / `store_choices(narrative, chapter, choices)` nei dati della narrativa (`DATA_KEY = "pyarchinit_media"`); `chapter_paragraphs(chapter, graph=None)`; `chapter_media_candidates(graph, chapter, connection, thumb_base="", resize_base="")` (i media delle unità del capitolo e della loro catena di prova, al massimo `MAX_CANDIDATES = 40`); `media_messages(...)`, `parse_choices(text, candidates, n_paragrafi, massimo=MAX_PER_CHAPTER)` (JSON controllato: solo chiavi dei candidati, niente doppioni, paragrafo dentro il capitolo, didascalia fino a `MAX_CAPTION = 200`), `auto_choices(paragraphs, candidates, massimo=3)`; `choose_media(graph, narrative, *, chat, model="", lang=None, connection=None, media_base=("", ""), progress=None, cancelled=None) -> MediaReport` (al massimo `MAX_PER_CHAPTER = 4`, temperatura zero); `media_registry(graph, narrative, connection, media_base=("", ""), *, max_file, budget, render_3d=True)` (viste dei modelli 960×720 con `render_models_png`, GLB e video nella pagina fino a `MAX_MEDIA_FILE` 15 MB e `MAX_MEDIA_FILES` 60 MB) e `add_media(pagina, per_capitolo, registro, lang)`.
- **`modules/s3dgraphy/em_narrative_html.py`** — nuovo `group_units(pagina, graph, narrative, ordine, registro, lang)`: al posto delle schede in fila della libreria, il blocco «Unità del capitolo» con una riga per unità che si apre sulla tabella dei paradati (proprietà, valore, provenienza per documento con i suoi estrattori); il pannello delle fonti apre anche immagini, video e il visore `<model-viewer>`.
- **`modules/s3dgraphy/em_narrative_tab.py`** — pulsante «Scegli i media», `MediaThread(path, cfg, conn, bases, write_lang=None, parent=None)` (chat a temperatura 0).
- **`modules/s3dgraphy/sync/em_native_import.py`** — `build_rapporti`: `is_after` fra due US si scrive `>` / `<` come fra gli altri tipi (diventava «Copre» e tornava `overlies`); l'andata e ritorno di TempluMare non perde più archi dell'originale.
- Suite: **2386 passati, 2 skip, 1 xfail, 0 falliti** (+20 test).

### English

New `em_narrative_media`: per-chapter media candidates from the database, an AI choice at temperature zero (validated JSON) or an automatic one, stored in the narrative data (`pyarchinit_media`, keyed by anchor and title); the HTML gets figures after the chosen paragraph, hotspots whose panel shows the image, the video or a 3D viewer (Google model-viewer, loaded on demand). `em_narrative_html.group_units` replaces the flat list of cards with a "Units of the chapter" block (one collapsible row per unit with its paradata table). `is_after` between two US is now kept as `>`/`<` and exported back as `is_after`. New "Choose the media" button (`MediaThread`). Tests: 2386 passed (+20).

---

## [narrativa-indice-fonti-5.13.129] — 2026-10-17

### Italiano

**La narrativa esportata con l'indice, i sottotitoli e le fonti di ogni capitolo, che nell'HTML sono hotspot; e la causa vera degli arresti della suite** — pyarchinit tag `narrativa-indice-fonti-5.13.129-alpha` (solo dev), commit `70598dab` (tutorial `3065f74a`).

- **`modules/s3dgraphy/em_narrative_html.py`** (nuovo, sopra gli export della libreria senza toccarla) — `add_index(pagina, lang=None)` (indice dell'HTML, capitoli raggruppati per parte, sottotitoli «###» come titoli); `Source` (doc_id, name, description, url, uses); `unit_sources(graph, unit_ids)` (unità → proprietà → estrattore o combinatore → documento); `chapter_units(graph, chapter)`; `sources_for_chapters(graph, narrative)`; `sources_registry(graph, fonti, connection, thumb_base, resize_base, *, max_file, budget)` (file dai media della riga del documento, nella pagina fino a `MAX_FILE_IN_PAGE` 2 MB e `MAX_FILES_IN_PAGE` 25 MB); `add_sources(pagina, per_capitolo, registro, lang)` (riga «Fonti del capitolo», hotspot con scheda al passaggio e pannello al clic); `align_chapters(pagina, titoli)`, `align_titles(visti, attesi)`; `improve_docx(dati, graph, narrative, lang=None)` (campo TOC con `updateFields`, Heading 2, corsivo, fonti dei capitoli).
- **`modules/s3dgraphy/em_narrative.py`** — `export_file(..., media_base=None)` passa dal livello HTML/DOCX; `export_pdf` con indice (`TableOfContents`, due passate), segnalibri del PDF, sottotitoli, corsivo e fonti dei capitoli.
- **`tests/sync/conftest.py`** — importa per prima la fixture che mette OpenBLAS a un thread: gli arresti intermittenti della suite (dock di GeoArchaeo) venivano da dieci thread di OpenBLAS.
- Suite: **2366 passati, 2 skip, 1 xfail, 0 falliti** (+26 test), due esecuzioni complete senza arresti.

### English

New `em_narrative_html` layer over the library exports: contents in HTML (anchors, parts grouped, subheadings), PDF (ReportLab TOC with page numbers and PDF outline) and DOCX (TOC field updated by Word on open); Markdown subheadings and italics rendered in all three; a per-chapter sources line following the paradata chain; in the HTML every source is a hotspot (hover card with preview, click panel with the embedded file). The intermittent suite crash came from multi-threaded OpenBLAS (import order in `tests/sync/conftest.py`). Tests: 2366 passed (+26).

---

## [narrativa-del-file-5.13.128] — 2026-10-17

### Italiano

**La narrativa che il file porta di suo resta sua** — pyarchinit tag `narrativa-del-file-5.13.128-alpha` (solo dev), commit `744f148b`.

- **`modules/s3dgraphy/em_narrative.py`** — nuovi `ensure_narrative(graph, lang=None, *, write_lang=None)` (crea dal template se manca, fa crescere solo una narrativa con `template_id`; quella del file resta com'è) e `needs_template_choice(graph) -> bool`; `scaffold(graph, lang=None, *, write_lang=None)` scrive i capitoli nuovi nella lingua scelta, traduce i titoli fissi (`_TITOLI_FISSI`, dieci lingue) e li allinea a quelli esistenti in un'altra lingua (niente doppioni nella fusione per titolo della libreria); `generate(..., write_lang=None)` passa da `ensure_narrative` e scrive nella lingua scelta (istruzioni it/en, le altre chieste per nome: `_scrivi_in`); `is_presentation` solo nelle narrative del template (titolo fisso in qualunque lingua, altrimenti il primo capitolo se non è di una persona), `chapter_by_key` di conseguenza; `carry_over(..., *, replace=False)` può sostituire la narrativa che il grafo nuovo ha già; nuovo messaggio `narrative_import_newer`.
- **`modules/s3dgraphy/em_export.py`** — `_keep_narrative(path, contenitore, graph, site, imported_at=None)`: vince la più recente fra file di lavoro (mtime) e importazione; `export_site` passa `source_imported_at(connection_url, site)`.
- **`modules/s3dgraphy/sync/em_sources.py`** — nuovo `source_imported_at(db, sito) -> Optional[float]`.
- **`modules/s3dgraphy/em_narrative_tab.py`** — tendina «Lingua della prosa» (`_LINGUE`), `_chiedi_capitoli(parent, quanti)` per «Prepara i capitoli» su una narrativa del file, `NarrativeThread(..., write_lang=None)`.
- Suite: **2340 passati, 2 skip, 1 xfail, 0 falliti** (+24 test).

### English

A file's own narrative (TempluMare: 13 canonical chapters by E. Demetrescu, English, no `template_id`) no longer receives the `site_story` chapters by itself: new `ensure_narrative` / `needs_template_choice`, "Prepare the chapters" asks each time. `is_presentation` recognises the template's Presentation only. The prose language is chosen in the panel (`write_lang` on `scaffold`, `generate`, `NarrativeThread`), fixed titles translated and aligned across languages. Re-exporting a site imported from an em.json keeps the newer narrative (`_keep_narrative(imported_at=)`, `carry_over(replace=)`, `source_imported_at`). Tests: 2340 passed (+24).

---

## [media-3d-process-5.13.127] — 2026-10-17

### Italiano

**QGIS si chiudeva chiudendo il riepilogo dell'importazione di un em.json con i media: le viste 3D fuori da QGIS** — pyarchinit tag `media-3d-process-5.13.127-alpha` (solo dev), commit `55cca558`.

- **`modules/utility/media_preview.py`** — nuovo `render_models_png(jobs, size=(400, 400), *, progress=None, timeout=180.0) -> Dict[str, Optional[str]]`: disegna le coppie (modello, png) in **un processo Python a parte** (lo stesso Python di QGIS, da `python_env.pip_interpreter()`), una riga di esito per modello; un modello che fa cadere il processo o che supera il tempo resta senza vista e gli altri continuano in un processo nuovo; oltre 300 MB non si apre. `render_model_png(src, out, size)` passa di lì (alza `RuntimeError` col perché). `make_previews(..., model_png=None, model_error=None)`: il disegno già fatto, o il suo errore, senza riprovare. Interni: `_disegna` (pyvista, solo nel processo figlio), `_servi`, `_un_processo`, `_avvia`, `_interprete`, `_AVVIO`, `_SEGNO`, `_TEMPO_PER_MODELLO`.
- **`modules/s3dgraphy/sync/em_media_import.py`** — `import_emjson_media` disegna tutti i modelli 3D dell'em.json in un lotto prima delle miniature.
- Causa: su macOS ogni `pv.Plotter(off_screen=True)` lasciava viva una `vtkCocoaGLView` dopo `close()`; alla prima notifica della finestra VTK chiamava un oggetto già distrutto (`-[vtkCocoaGLView modifyDPIForBackingScaleFactorOfWindow:]`).
- Suite: **2316 passati, 2 skip, 1 xfail, 0 falliti** (+8 test).

### English

On macOS every pyvista off-screen render left a VTK Cocoa view alive after `plotter.close()`, and the next window notification (closing the em.json import summary) crashed QGIS. New `render_models_png(jobs, size, *, progress, timeout)` renders 3D model views in one separate Python process (the QGIS Python found by `pip_interpreter()`), with a per-model timeout and recovery when a model kills the child; `render_model_png` goes through it; `make_previews` gains `model_png` / `model_error`; the em.json media import renders all models in one batch. Tests: 2316 passed (+8).

---

## [matrix-paradata-groups-5.13.126] — 2026-10-17

### Italiano

**Matrice: i paradati nel gruppo della loro unità, come EMStudio** — pyarchinit tag `matrix-paradata-groups-5.13.126-alpha` (solo dev), commit `25efd8e0`.

- **`modules/utility/em_matrix_layout.py`** — `LayoutConfig.paradata_groups` (vero di norma) e i parametri del gruppo (`paradata_h`, `paradata_gap`, `paradata_row_gap`, `group_pad`, `group_gap`); nuova `Group` e `Layout.groups`; `_gruppi_dei_paradati` (catena has_property → has_data_provenance → combines → extracted_from, istanze per ogni unità) e `_impagina_gruppo`; i paradati escono dal calcolo dei livelli, le righe della fascia si alzano col gruppo più alto, i paradati senza unità hanno una fascia loro.
- **`modules/utility/em_matrix_model.py`** — nuovo `summary_text(model)`: «114 unità · 739 paradati · 3 epoche · 90 rapporti».
- **`em_matrix_svg.py` / `em_matrix_view.py`** — la cornice tratteggiata di ogni gruppo; **`em_matrix_panel.py`** usa `summary_text`.
- TempluMare: impaginazione 0,06 s invece di 2,46 s, 111 gruppi. Suite: **2308 passati, 0 falliti** (+10 test).

### English

The matrix panel lays out stratigraphic units only; each unit carries its paradata group under its box (one row per chain step, shared paradata re-instanced per group as in EMStudio, lines kept inside the group, dashed frame in view and SVG). New `Group`, `Layout.groups`, `summary_text(model)`. 2308 passed, 0 failed.

---

## [em-import-5.13.125] — 2026-10-17

### Italiano

**Importare TempluMare in un database nuovo come lo vuole pyArchInit** — pyarchinit tag `em-import-5.13.125-alpha` (solo dev), commit `f43420bc` (codice) e `f1905371` (tutorial).

- **`modules/s3dgraphy/sync/em_native_import.py`** — `build_rapporti` scrive ogni rapporto anche sulla scheda collegata con `inverse_rapporto(segno)` (tabella a coppie della libreria, dieci lingue, anche minuscolo); nuovi `plan_period_codes(periodi)`, `us_period_code(codici, ...)`, `site_definition(graph)` (HC1 o nome del grafo), `site_toponyms(graph)` (catena `LocationNodeGroup`), `site_thesaurus_entries`, `thesaurus_lingua(locale)`, `unique_sigla(estesa, prese)`.
- **`modules/s3dgraphy/sync/graph_ingestor.py`** — `rapporti` mai NULL (`[]`), datazione e `cont_per` dalla periodizzazione, codici periodo 1…n, scheda sito con definizione e toponimi e voci del thesaurus (`_completa_scheda_sito`, `_aggiungi_al_thesaurus`); anteprima e scrittura completano la scheda con la stessa funzione (`_completa`); `_values_equal` confronta i rapporti senza ordine né maiuscole.
- **`modules/s3dgraphy/sync/paradata_edge_resolver.py`** — `refine_generic_connections` indipendente dall'ordine degli archi: il verso scritto vince, le linee estrattore → proprietà si tipizzano per ultime.
- **`modules/utility/site_toponyms.py`** (nuovo, puro) — `SITE_DEFINITION_CODE`, `TOPONYM_CODES` (1.2–1.5), `NAZIONI_IT`, `REGIONI_IT`, `PROVINCE_IT`, `toponym_choices(dal_thesaurus, lingua)`; la scheda sito legge i toponimi dal thesaurus.
- **`modules/utility/combo_value.py`** — nuovo `add_items_keeping_text(combo, items)`: la scheda Periodizzazione non sostituisce più la datazione del primo record con la prima epoca del CSV.
- Suite: **2298 passati, 2 skip, 1 xfail, 0 falliti** (+24 test).

### English

em.json import: relations written on both records (library pair table), never-NULL `rapporti`, dating and period codes from the periodization, site definition from the declared heritage or graph name, toponyms from the location chain, all added to the thesaurus (new codes 1.2–1.5, read by the site form via the new `site_toponyms` module). The preview counts what the write changes. The Periodizzazione sheet keeps the record's dating (`add_items_keeping_text`). Paradata edge typing is order-independent. 2298 passed, 0 failed.

---

## [incongruenze-5.13.124] — 2026-10-17

### Italiano

**Le incongruenze vere, sistemate; dalla s3dgraphy dev57 proprietario originale, indirizzi alternativi e conto dei proxy 3D** — pyarchinit tag `incongruenze-5.13.124-alpha` (solo dev), commit `e3372b6c`.

- **`tabs/Thesaurus.py`** — `lang_files` con dieci lingue: le pagine `codici_el/pt/ro.html` si aprono (prima la pagina inglese).
- **`tabs/codici_*.html`** (10 lingue) e **`scripts/generate_thesaurus_html.py`** — 15 codici corretti (3.1, 3.2, 3.3, 3.11, 7.2, 7.7, 7.8, 9.2, 10.2–10.6, 10.12, 10.15) e 30 aggiunti (2.20–2.43, 11.12–11.16, 12.7), letti dal codice delle schede; via il refuso dopo `<html lang="it">`.
- **`scripts/fill_thesaurus.py`** e database di esempio — `tomba_table` 7.2 è lo stato di conservazione.
- **`modules/utility/textTosql.py`** — nuovi `MakeSQL.make_local_request(prompt, db_type, parent=None)` ed `explain_local_request(sql_query, parent=None)`: GGUF `<home>/bin/phi3_text2sql.gguf` con llama-cpp-python, poi Ollama, altrimenti un messaggio (prima `AttributeError` dalla scheda US).
- **`modules/utility/pyarchinit_home.py`** — nuovi `default_workspace_dir()` e `mirror_workspace(override)`; `gui/pyarchinitConfigDialog.py` li usa, così «Reset» non toglie più `PYARCHINIT_WORKSPACE_DIR` (la libreria tornava a `~/pyarchinit`).
- **`modules/s3dgraphy/sync/em_media_import.py`** — `owners_of_properties` col proprietario originale (`s3dgraphy.ownership.original_owner`); `collect_files` porta `addresses`, e un file nel bucket con copia sul disco si importa.
- **`modules/s3dgraphy/sync/em_native_import.py`** — nuovo `proxy_text(graph)` (`api.units_without_3d`), mostrato nel riepilogo dell'importazione (`s3dgraphy_dot_bridge._import_breakdown`).
- **Documenti** — README e docstring di `modules/s3dgraphy/sync`; GeoArchaeo ricopiato (documenti allineati al motore 1.3.1); tutorial 01, 03, 13, 36 in dieci lingue.
- Suite: **2274 passati, 2 skip, 1 xfail, 0 falliti** (+35 test).

### English

Thesaurus code pages open in all ten languages and list the codes the forms really read (15 corrected, 30 added); tomb code 7.2 is the state of preservation. New `MakeSQL.make_local_request` / `explain_local_request` (local GGUF via llama-cpp-python, then Ollama). New `default_workspace_dir()` / `mirror_workspace()`: the settings «Reset» no longer drops the workspace env var. em.json media import: original owner of a shared property, alternative addresses; new `proxy_text(graph)` in the import summary. Sync README, GeoArchaeo docs and tutorials 01, 03, 13, 36 aligned with the code. 2274 passed, 0 failed.

---

## [s3dgraphy-dev57-5.13.123] — 2026-10-17

### Italiano

**s3dgraphy 1.6.0.dev45 → dev57 e dtcstamp 0.1.5: niente si rompe, cose nuove da usare** — pyarchinit tag `s3dgraphy-dev57-5.13.123-alpha` (solo dev), commit `16c5f8ee`.

- **`requirements.txt`** — `s3dgraphy==1.6.0.dev57`, `dtcstamp>=0.1.5` (l'unica dipendenza che cambia). Python puro, Python ≥3.9.
- **Cosa tocca il plugin** — il proiettore della libreria scrive ogni `has_first_epoch` una sola volta, con id `<unità>_has_first_epoch_<epoca>` (la correzione a monte del doppione tolto lato plugin nella 5.13.122); per saggi ogni grafo porta solo i paradati raggiunti dalle sue unità; `resources.locate.resolve` prova anche gli indirizzi alternativi di una risorsa; le regole visive 1.6.36 aggiungono `threed_instances`; in `crdt` l'orologio delle operazioni va al millisecondo, `make_op` non cambia.
- **Nuovo e usabile** — `container.merge_graphs`, `api.threed_instances` / `units_without_3d`, `api.entity_epoch`, `resources.storage_rows` / `find_moved` / `object_store` / `alignment`, `room_import`.
- Suite: **2239 passati, 2 skip, 1 xfail, 0 falliti**, identica con dev45 e dev57; andata e ritorno di TempluMare_v3.2 (1946 nodi) identica.

> Nota: le voci dalla 5.13.63 alla 5.13.122 non sono ancora riportate qui; il registro completo è in `dev_logs/CHANGELOG.md` del plugin.

### English

s3dgraphy pinned to 1.6.0.dev57 and dtcstamp to >=0.1.5. The library projector now writes each `has_first_epoch` once (id `<unit>_has_first_epoch_<epoch>`), the upstream fix of the duplicate the plugin removed in 5.13.122; per-saggio graphs carry only the paradata their units reach; the resolver tries a resource's alternative addresses; visual rules 1.6.36 add `threed_instances`; `crdt` operation clocks go to the millisecond while `make_op` is unchanged. New and usable: `merge_graphs`, `threed_instances` / `units_without_3d`, `entity_epoch`, S3-compatible storage helpers, `room_import`. 2239 passed, 0 failed; the TempluMare round trip is identical. Entries 5.13.63–5.13.122 are not yet back-filled here; see the plugin's `dev_logs/CHANGELOG.md`.

---

## [rapporti-reciprocity-5.13.62] — 2026-10-10

### Italiano

**«Verifica rapporti»: 81 problemi su 81 erano falsi** — pyarchinit tag `rapporti-reciprocity-5.13.62-alpha` (solo dev), commit `fbb6bff6`.

Il projector fonde una coppia reciproca in **un** arco canonico (`is_overlain_by` è la lettura inversa di `overlies`, non un arco a parte), e il controllo cercava il verso inverso fra gli archi: ogni rapporto scritto bene risultava mancante. Sul sito di esempio 86 problemi, 81 «manca il reciproco», tutti con il rapporto già scritto in forma corta; il fix ne appendeva un doppione a quattro elementi su 38 righe a ogni clic.

- **`modules/utility/rapporti_check.py`** — la scansione `MISSING_RECIPROCITY` legge ora `attributes['rapporti']` delle due US e confronta su `(tipo di arco, us)`, non sulla parola né sull'arità; resta solo fra US vere (il fix scrive in `us_table`). `apply_edits` riconosce un rapporto da `rapporto + US` invece che dalla tupla intera.
- Misurato: 86 → **5** problemi (i 5 restanti sono i `temporal_unevaluable`, non automatici), reciproci mancanti 81 → **0**, righe toccate da un clic 38 → **0**; togliendo un reciproco davvero, 1 problema trovato, corretto e sparito alla riverifica.
- Test: +5 in `tests/sync/test_rapporti_check.py` (20) e `test_rapporti_check_live.py` riscritto (diceva che sul sito di esempio i reciproci mancanti ci devono essere: era il baco scritto come contratto). Suite: **1152 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.

### English

The projector folds a reciprocal pair into **one** canonical edge, and the check looked for the reverse direction among the edges, where it never is — so every correctly written relation was reported missing: 86 issues on the sample site, 81 of them «missing reciprocal», all already written in the two-element short form, with the fix appending a four-element duplicate across 38 rows on every click. The scan now reads `attributes['rapporti']` of both units and compares on `(edge type, us)`, ignoring the word and the arity; `apply_edits` recognises a relation by relation + unit. Sample site 86 → **5** issues, missing reciprocals 81 → **0**, rows touched per click 38 → **0**; remove one for real and it is found, fixed and gone. The live test, which asserted the sample site *has* missing reciprocals, is rewritten — that was the bug written as the contract. 1152 passed, 0 failed.

---

## [atlas-stale-basemap-5.13.61] — 2026-10-10

### Italiano

**Lo sfondo rotto di prima si sostituisce, non si riusa** — pyarchinit tag `atlas-stale-basemap-5.13.61-alpha` (solo dev), commit `29e942ff`.

La correzione dell'URL della 5.13.58 non arrivava a chi aveva già girato l'atlante: `is_base_map` confrontava in modo indulgente (decodifica + ricerca dell'indirizzo) e riconosceva anche il layer a doppia codifica, che l'atlante riusava. Misurato: `is_base_map(sorgente_rotta, "osm")` → `True`.

- **`modules/utility/atlas_overview.py`** — `is_base_map(source, kind)` confronta ora `"url=" + quote_tile_url(url)`, cioè l'indirizzo come deve stare scritto; nuova `is_stale_base_map(source, kind) -> bool`, che scioglie la codifica fino a due giri e riconosce una sorgente **nostra** di una versione precedente (un layer OSM aggiunto dall'utente ha la sorgente giusta e non casca qui).
- **`tabs/Gis_Time_controller.py`** — `_strati_nella_toc` raccoglie gli sfondi stantii, chiama `removeMapLayer` e ne costruisce uno buono, con una riga nel log.
- Misurato su un progetto con lo sfondo rotto già nel gruppo: dopo un giro il gruppo è `['Localizzazione', 'OpenStreetMap']`, lo sfondo usato ha la sorgente buona, il rotto non è più nel progetto.
- Test: +3 in `tests/utility/test_atlas_overview.py` (27). Suite: **1146 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.

### English

The 5.13.58 URL fix never reached anyone who had already run the atlas: `is_base_map` compared leniently and also matched the double-encoded layer, which the atlas then reused. `is_base_map` now compares the address as it must be written in the uri, and the new `is_stale_base_map` recognises one of ours from an earlier version — unwinding the encoding up to twice — while a user-added OSM layer keeps the right source and is left alone. The controller removes the stale ones and builds a good one, logging it. Measured on a project carrying the broken layer: afterwards the group is `['Localizzazione', 'OpenStreetMap']`, the basemap in use has the right source and the broken one is gone. 1146 passed, 0 failed.

---

## [paradata-graph-resolver-5.13.60] — 2026-10-10

### Italiano

**Estrattore ↔ proprietà: la decide il grafo, non l'ordine** — pyarchinit tag `paradata-graph-resolver-5.13.60-alpha` (solo dev), commit `997cdff3`. Risposta di E.D. su s3Dgraphy#25.

La correzione della 5.13.54 (`has_data_provenance` davanti a `extracted_from`) era un'euristica: scegliendo sempre la provenienza, una lettura vera non sarebbe stata riconosciuta mai. La regola vera sta in `s3dgraphy.property_source.reads_as_source(graph, extractor, prop)` — lettura se l'estrattore alimenta già un'**altra** proprietà — e `connection_resolver.candidate_edge_types(src, tgt, graph=graph)` la applica, offrendo `extracted_from` verso una proprietà solo allora.

- **`modules/s3dgraphy/sync/paradata_edge_resolver.py`** — nuova `resolve_edge_type_for_nodes(src, tgt, graph) -> (str, bool) | None`: `candidate_edge_types` nei due versi col grafo, poi il più specifico secondo `_CANDIDATE_ORDER`, che torna all'ordine del datamodel (`extracted_from` primo). Nuovo `_solo_col_grafo(edge_type, target_names)`: la via per classi non offre `extracted_from` verso una `PropertyNode`, come fa la libreria senza grafo. `refine_generic_connections` usa il risolutore col grafo; ricaduta sulla via per classi se la libreria non ha `connection_resolver`.
- Misurato su due grafi minimi con la catena EM: alimenta un'altra proprietà → `('extracted_from', False)`; alimenta quella proprietà → `('has_data_provenance', True)`; senza grafo → provenienza. Prima i tre casi collassavano in uno.
- Test: +4 in `tests/sync/test_paradata_edge_resolver.py` (20). Suite: **1143 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.

### English

The 5.13.54 fix (`has_data_provenance` ahead of `extracted_from`) was a heuristic: always choosing provenance, a genuine reading would never be recognised. The real rule is `property_source.reads_as_source` — a reading is an extractor that already feeds *another* property — and `connection_resolver.candidate_edge_types(src, tgt, graph=graph)` applies it, naming `extracted_from` towards a property only then. New `resolve_edge_type_for_nodes(src, tgt, graph)` asks the library in both directions with the graph and picks the most specific; `_CANDIDATE_ORDER` returns to the datamodel's order; the class-based path mirrors the library and never reads a property as a source, so what pyArchInit writes today is unchanged. Measured on two minimal graphs: another property → `extracted_from` forward; that property → `has_data_provenance` reversed; no graph → provenance. 1143 passed, 0 failed.

---

## [atlas-dot-on-top-5.13.59] — 2026-10-10

### Italiano

**Il pallino rosso sopra le tessere, non sotto** — pyarchinit tag `atlas-dot-on-top-5.13.59-alpha` (solo dev), commit `3f0ecd05`. Regressione della 5.13.57, segnalata da E. Cocca.

Nell'albero dei layer il primo figlio sta in cima e si disegna per ultimo, cioè sopra: `addLayer` accoda, quindi il puntino finiva sotto OSM. Stesso sbaglio in `theme_layers`, dove `setLayers` disegna sopra il primo della lista.

- **`modules/utility/atlas_overview.py`** — `theme_layers(sfondo, punto)` restituisce `[punto, sfondo]` (prima `[sfondo, punto]`), documentato «dal sopra al sotto».
- **`tabs/Gis_Time_controller.py`** — `_strati_nella_toc` usa `gruppo.insertLayer(0, punto)` e, quando il nodo c'è già ma non è il primo, `removeLayer` + `insertLayer(0, …)`: un progetto che ha girato l'atlante con la 5.13.57/58 si ripara da sé.
- Misurato: l'albero dà `['Localizzazione', 'OpenStreetMap']` a ogni giro e si ricompone dallo stato vecchio; `layersToRender()` dell'inserto dà lo stesso ordine. Prova a pixel con un server locale che serve una tessera verde: **250 984 pixel di tessera + 428 pixel rossi del pallino** sul foglio esportato (col vecchio ordine, 0 rossi).
- Test: +1 in `tests/utility/test_atlas_overview.py` (24), uno riscritto. Suite: **1139 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.

### English

A 5.13.57 regression: in the layer tree the first child is on top and drawn last, and `addLayer` appends, so the dot ended up under OSM; `theme_layers` had the same mistake, since `setLayers` draws the first entry on top. `theme_layers` now returns `[punto, sfondo]`, and the dot is inserted at index 0 of the group — and moved back there when it is present but not first, so a project that ran the atlas under 5.13.57/58 heals itself. Measured: the tree reads `['Localizzazione', 'OpenStreetMap']` every run and recovers from the old state. Pixel proof with a local server serving a green tile: **250 984 tile pixels and 428 red dot pixels** on the exported sheet, against 0 red with the old order. 1139 passed, 0 failed.

---

## [atlas-basemap-url-5.13.58] — 2026-10-10

### Italiano

**Lo sfondo dell'inserto: l'URL era codificato due volte** — pyarchinit tag `atlas-basemap-url-5.13.58-alpha` (solo dev), commit `5a952df1`.

```
mio:          url=https%3A%2F%2Ftile.openstreetmap.org%2F%7Bz%7D%2F...
QGIS (buono): url=https://tile.openstreetmap.org/%7Bz%7D/%7Bx%7D/%7By%7D.png
```

`quote(url, safe="")` codificava anche `:` e `/`: QGIS decodifica una volta e trova una stringa ancora codificata, non un indirizzo. Nel pannello del layer: **29 700 errori di cache, zero tessere trovate**, con layer valido, estensione giusta e matrice dei tasselli completa.

- **`modules/utility/atlas_overview.py`** — nuova `quote_tile_url(url) -> str`, che codifica **solo** `{`, `}`, `&`, `=` (costante `_DA_CODIFICARE`); `base_map_uri` scrive ora l'uri parola per parola come QGIS, `tilePixelRatio=1` compreso.
- Prova con un server di tessere locale che registra le richieste, stessa mappa e stesso export: vecchia codifica **0 richieste / 0,0%** dei pixel, nuova **6 richieste / 5,7%** dei pixel con la tessera — e il 5,7% è la quota di pagina della cornice della mappa (60×60 mm su A4 orizzontale).
- Test: +3 in `tests/utility/test_atlas_overview.py` (23), uno dei quali confronta l'uri parola per parola con quella letta nel pannello di QGIS, più un vecchio allineato. Suite: **1138 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.
- Nota di migrazione: un layer `OpenStreetMap` già messo nella TOC da una versione precedente porta la sorgente sbagliata e va cancellato; `is_base_map` non lo riusa, ma resta in mezzo.

### English

`quote(url, safe="")` encoded `:` and `/` as well, so QGIS decoded once and got a still-encoded string — not an address. The layer panel showed **29 700 cache errors and zero tiles found**, with a valid layer, the right extent and a complete tile matrix. New `quote_tile_url(url)` encodes only `{`, `}`, `&` and `=`, and `base_map_uri` now writes the uri exactly as QGIS writes it, `tilePixelRatio=1` included. Proven against a local tile server that logs requests: old encoding 0 requests and 0.0% of the sheet, new encoding 6 requests and 5.7% — the map frame's exact share of an A4 landscape page. 1138 passed, 0 failed. A basemap layer added to the TOC by an earlier version carries the broken source and should be deleted.

---

## [atlas-inset-theme-5.13.57] — 2026-10-10

### Italiano

**L'inserto passa dalla TOC e da un tema mappa** — pyarchinit tag `atlas-inset-theme-5.13.57-alpha` (solo dev), commit `01ec5730`. Disegno di E. Cocca.

Escluso misurando: la rete porta la tessera (HTTP 200, 34 948 byte, thread principale e di lavoro, PAC di sistema acceso e spento), un **server di tessere locale** dà lo stesso bianco, `&crs=EPSG:3857` non cambia niente, il layer è valido con l'estensione giusta. **Al server locale non è arrivata nemmeno una richiesta**: non è il render che perde le tessere, non le chiede.

- **`modules/utility/atlas_overview.py`** — nuovi `GROUP_NAME`, `THEME_NAME`, `PUNTO_NAME`, `theme_layers(sfondo, punto) -> list`, `is_base_map(source, kind) -> bool`.
- **`tabs/Gis_Time_controller.py`** — `_sfondo_e_puntino` **rimosso**, sostituito da `_gruppo_dell_inserto()`, `_strati_nella_toc(centro_3857)` e `_tema_dell_inserto(sfondo, punto)`. Il gruppo sta in fondo all'albero e spento; lo sfondo si riconosce dalla sorgente, non dal nome; il tema si costruisce con `QgsMapThemeCollection.MapThemeRecord` + `MapThemeLayerRecord` e non da `createThemeFromCurrentState`, così il canvas non si tocca. La mappa dell'inserto usa `setFollowVisibilityPreset(True)` + `setFollowVisibilityPresetName`, non più `setKeepLayerSet(True)` + `setLayers`. `_butta_via_la_panoramica` non rimuove più nulla.
- Misurato su un progetto vero, due giri: un gruppo, dentro `OpenStreetMap` e `Localizzazione`, gruppo spento, tema con 2 layer, 1 feature nel puntino, 2 layer nel progetto; `layersToRender()` dell'inserto dà quei due, risolti dal tema.
- Test: +4 in `tests/utility/test_atlas_overview.py` (20), 5 vecchi ripuntati. Suite: **1135 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.
- **Non verificato**: la resa delle tessere. Offscreen il provider XYZ non ne chiede nessuna, nemmeno a un server locale.

### English

The inset now goes through the layer tree and a map theme, E. Cocca's design. Ruled out by measurement: the network delivers the tile (main thread and worker, system PAC on and off), a **local** tile server gives the same white, `crs` in the URI changes nothing, the layer is valid with the right extent — and **not one request reached the local server**: the render never asks. So the off-tree `setLayers()` is gone. New `GROUP_NAME` / `THEME_NAME` / `PUNTO_NAME`, `theme_layers`, `is_base_map`; the controller gains `_gruppo_dell_inserto`, `_strati_nella_toc`, `_tema_dell_inserto` and loses `_sfondo_e_puntino`. The group sits at the bottom of the tree, unchecked; the basemap is matched by source, not name; the theme is built from `MapThemeRecord` rather than the current state, so the canvas is never touched; the map follows the preset. Nothing is removed at the end. Over two consecutive runs nothing multiplies, and the inset's `layersToRender()` resolves to exactly the basemap and the dot. 1135 passed, 0 failed. Tile rendering remains unverified offscreen.

---

## [atlas-inset-5.13.56] — 2026-10-10

### Italiano

**«osm no»: non era OSM, era che l'inserto non c'era** — pyarchinit tag `atlas-inset-5.13.56-alpha` (solo dev), commit `fbad76f9`.

Escluso misurando: layer XYZ valido (osm e satellite), rete che porta la tessera con HTTP 200 e 34 948 byte (`curl` e `QgsNetworkAccessManager.blockingGet`), URI corretto, strati aggiunti al progetto. Il PAC di sistema **è** rotto (`ProxyAutoConfigURLString: %0A`) ma **non** è la causa: disattivandolo la resa è identica. La causa: `overview_indexes` chiama inserto «ogni mappa tranne la grande», e dei 23 modelli preparati solo 8 hanno due mappe — sui 15 restanti l'inserto non esisteva.

- **`modules/utility/atlas_template.py`** — `capabilities` guadagna la chiave `overview` (`len(_MAPPA.findall(xml)) >= 2`); `what_to_add` include `"overview"`. Nuove `inset_rect(main_rect) -> (x, y, w, h) | None` e `_add_overview(layout) -> int`, più `_main_map(layout)`; costanti `INSET_FRACTION = 0.20`, `INSET_MARGIN_MM = 3.0`, `INSET_MIN_MM = 18.0`, `INSET_MAX_MM = 45.0`. L'inserto va dentro il rettangolo della mappa grande, in basso a destra, `id="overview"`, cornice e fondo bianco, `zValue` sopra la mappa. `add_items` crea la pagina nuova **solo** se mancano titolo o matrice. `to_prepare` legge anche la copia `+ Time Manager` e la rifà quando è stantia (le copie sono del plugin; l'originale non si sovrascrive mai).
- **`tabs/Gis_Time_controller.py`** — `_prepara_panoramica` scrive nel log quando il modello ha una sola mappa, invece di uscire in silenzio.
- Misure: A4 → inserto 37 mm su mappa 185 mm; A0 → 45 mm (tetto) su mappa 949 mm; nessuna pagina aggiunta quando manca solo l'inserto. Cartella dei modelli: **15 copie rifatte, 23 su 23 con inserto**, 0 rimaste.
- Test: +9 in `tests/utility/test_atlas_template_prepare.py` (24), 7 vecchi allineati alla chiave nuova in due file. Suite: **1132 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.
- **Non verificato**: la resa delle tessere nell'export della tavola. Headless la tela resta vuota anche con layer valido, rete buona e PAC escluso.

### English

Not OSM. Ruled out by measurement: the XYZ layer is valid, the network delivers the tile (HTTP 200, 34 948 bytes, via `curl` and via `QgsNetworkAccessManager.blockingGet`), the URI is right, the layers reach the project, and the machine's broken proxy auto-config is **not** the cause — disabling it changes nothing. The cause: `overview_indexes` treats «every map but the big one» as the inset, and only 8 of the 23 prepared templates have two maps, so on the other 15 there was no inset to fill. `capabilities` gains `overview`; `inset_rect` / `_add_overview` place a framed white square — 20% of the main map's short side, capped at 45 mm (A4 → 37, A0 → 45) — inside the main map, bottom right, with `id="overview"`. The new page is created only when the title or the matrix is missing. `to_prepare` now refreshes a stale `+ Time Manager` copy; 15 refreshed, 23 of 23 carry the inset. The generator logs a single-map template instead of passing in silence. 1132 passed, 0 failed. Tile rendering in the sheet export is still unverified.

---

## [location-groups-back-5.13.55] — 2026-10-10

### Italiano

**I luoghi tornano nell'em.json: EMStudio dev.27 regge gli archi** — pyarchinit tag `location-groups-back-5.13.55-alpha` (solo dev), commit `780721cf`.

- **`modules/s3dgraphy/sync/graph_projector.py`** — `GraphProjector.populate_graph(..., location_groups=...)` passa da `False` a **`True`**. Il default era spento dal 2026-10-08 per un motivo solo, bisezionato su quattro file: finché nell'em.json c'era anche un solo arco `is_in_location`, la vista Matrix di EMStudio ammucchiava tutte le unità nella prima fascia (6 gruppi con 0 archi → funziona; 2 gruppi con 52 archi → no). EMStudio **v1.6.0-dev.27** corregge quello, quindi il motivo è scaduto. `_drop_location_memberships` resta e serve chi passa `False`.
- Nessun simbolo nuovo o rimosso: cambia solo il valore di default di un parametro già pubblico.
- Export del sito di esempio, misurato: 70 nodi / 314 archi → **76 / 420**, con 6 gruppi (2 `study`, 4 `toponym`), **106 `is_in_location`** di cui 3 la catena toponimica, 0 gruppi senza `data.kind`, rilettura con 6 `LocationNodeGroup`, 0 degradati, 0 avvisi.
- Test: i tre che fissavano il default a spento in `tests/sync/test_graph_projector_multisite.py` ora lo fissano ad acceso, con la motivazione scaduta scritta accanto, più uno che tiene aperta la via del `False`. Suite: **1125 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.
- **Non verificato**: la resa della Matrix in EMStudio sul file nostro — controllo visivo dentro l'applicazione.

### English

`location_groups` defaults to `True` again. It had been off since 2026-10-08 for one reason, bisected over four files: as long as the em.json carried even a single `is_in_location` edge, EMStudio's Matrix piled every unit into the first band. EMStudio v1.6.0-dev.27 fixes that, so the reason has expired; `_drop_location_memberships` stays for callers passing `False`. No symbol added or removed — only a public parameter's default. The demo site's export goes from 70 nodes / 314 edges to **76 / 420**, with 6 place groups, 106 `is_in_location` (3 of them the toponym chain), no group missing `data.kind`, and a clean read-back. 1125 passed, 0 failed. The Matrix rendering itself is a visual check inside the app and is not verified here.

---

## [s3dgraphy-dev42-5.13.54] — 2026-10-10

### Italiano

**s3dgraphy a dev42: cadono due pezze, e una coppia di nodi cambiava significato** — pyarchinit tag `s3dgraphy-dev42-5.13.54-alpha` (solo dev), commit `d06112c8`.

- **`requirements.txt`** — pin `s3dgraphy==1.6.0.dev40` → `==1.6.0.dev42`; `ext_libs/s3dgraphy` rivendorizzato (`pip --no-deps --target`, git-ignored). dev42 porta i due fix di E.D. su s3Dgraphy#25 (gruppi che tengono il `kind` in em.json; proiezione SQLite filtrata per sito) e le PR #29 e #30 aperte da qui e mergiate.
- **`modules/s3dgraphy/sync/graph_projector.py`** — **rimossi** `_site_filtered_importer` (context manager) e `_IMPORTER_PATCH_LOCK`, più gli `import contextlib` / `import threading` rimasti senza uso: la libreria passa ora `filters={"sito": …}` da sé. Misurato sul demo a dieci siti: **70 nodi e 314 archi identici** con e senza la pezza. `_prune_foreign_site_nodes` resta come guardia per yEd/em.json ma pota **0** nodi.
- **`modules/s3dgraphy/em_export.py`** — **rimosso** lo shim che rispecchiava `node.kind` in `attributes['kind']` prima di serializzare. Verificato: l'em.json del demo coi gruppi esce con `data.kind` su tutti e 6 e la rilettura li ridà come `LocationNodeGroup` (0 degradati a `Node`, 0 avvisi).
- **`modules/s3dgraphy/sync/paradata_edge_resolver.py`** — in `_CANDIDATE_ORDER`, `has_data_provenance` passa **davanti** a `extracted_from`. La `connections 1.6.34` ha allargato `extracted_from` ad accettare una `PropertyNode` come bersaglio, quindi la coppia Extractor ↔ property combaciava con due regole e vinceva quella in avanti: «l'estrattore ha letto la proprietà» invece di «la proprietà ha preso il valore dall'estrattore». Le due regole si sovrappongono solo lì.
- Test: nessun file nuovo; `tests/sync/test_paradata_edge_resolver.py` (16) copriva già il caso e lo ha intercettato. Suite: **1126 passati, 1 skip, 1 xfail, 8 errori d'ambiente, 0 falliti**.

### English

The pin moves to `s3dgraphy==1.6.0.dev42` (re-vendored), which carries E.D.'s two fixes for s3Dgraphy#25 and the #29/#30 PRs from here. `_site_filtered_importer` and its lock are **gone** — the library now passes `filters={"sito": …}` itself, and the ten-site demo gives the same 70 nodes / 314 edges either way — as is the `kind` mirror in `em_export`: the demo's em.json with groups keeps `data.kind` on all six and reads back as six `LocationNodeGroup`s, none degraded, no warnings. `_prune_foreign_site_nodes` stays as a guard for the non-filtering paths but prunes 0. In `_CANDIDATE_ORDER`, `has_data_provenance` moves ahead of `extracted_from`: `connections 1.6.34` widened `extracted_from` to accept a `PropertyNode` target, so the Extractor ↔ property pair matched two rules and the forward one won, reversing what a pyArchInit sheet means. 1126 passed, 0 failed.

---

## [atlas-labels-perslide-5.13.53] — 2026-10-09

### Italiano

**I numeri delle US si ricalcolano per ogni tavola** — pyarchinit tag `atlas-labels-perslide-5.13.53-alpha` (solo dev), commit `12541c12`.

- **`tabs/Gis_Time_controller.py`** — nuovo `_aggiorna_etichette_us(layer, campi)`, chiamato **dentro** il ciclo delle tavole, subito dopo che il filtro del livello è stato applicato. L'elenco si calcolava una volta sola, prima del ciclo: quali US siano coperte dipende dal livello (1 su tutto il sito, 19 al livello 12) e **gli id delle feature cambiano quando cambia la `subsetString`** — misurato sullo stesso layer, fra i due elenchi di id non ce n'era nemmeno uno in comune, quindi `$id IN (…)` non corrispondeva a nulla e nessun numero compariva.
- Test: +2 in `tests/utility/test_atlas_labels.py` (ora 20), uno dei quali tiene l'ordine fra filtro ed elenco, perché invertirlo rimette il baco.

### English

New `_aggiorna_etichette_us`, called **inside** the per-sheet loop right after the level filter is applied. The id list was computed once before the loop, but which units are covered depends on the level and **feature ids change with the subset string** — the two id lists had nothing in common, so `$id IN (…)` matched nothing and no unit number was drawn, while the elevations, which carry no such filter, were fine.

---

## [atlas-labels-5.13.52] — 2026-10-09

### Italiano

**Numero dell'unità in un cerchio, quota sopra la linea, niente sovrapposizioni, solo le US che si vedono** — pyarchinit tag `atlas-labels-5.13.52-alpha` (solo dev), commits `f6eb2fac` + `205c88b7`.

- **`modules/utility/atlas_labels.py`** (nuovo) — `US_FIELDS`, `QUOTA_FIELDS`, `US_GROUP_FIELDS`, `US_GROUP_FIELDS_ALT`, `STACK_FIELD`; costanti misurate `QUOTA_LINE_MM = -2.7`, `QUOTA_OFFSET_MM = -4.2`, `US_TEXT_MM = 2.2`, `QUOTA_TEXT_MM = 2.0`, `CALLOUT_MIN_MM = 2.0`; funzioni `label_field(fields, candidates)`, `quota_expression(field)`, `largest_per_group(rows)`, `ids_expression(ids)`, `us_labeling(fields, ids=None)`, `quota_labeling(fields)`, `labelled_ids(layer, group_fields=None)`, `_niente_sovrapposizioni(impostazioni)`, `_richiamo()`, `_testo(dimensione_mm, grassetto, colore)`.
- Dove va la quota **non è stato dedotto ma misurato**: simbolo di `quote_us_view.qml` reso a 300 dpi e contati i pixel — il simbolo sta sopra l'ancora (da −2,7 a −0,8 mm) e la linea orizzontale è la riga più larga, a −2,7 mm. L'offset delle etichette ha il verso **opposto** a quello dei marcatori, quindi il testo va a −4,2 mm.
- Non sovrapposizione via `QgsLabelThinningSettings` + `QgsSimpleLineCallout` (la linea di richiamo quando l'etichetta si sposta); le US coperte si escludono con `labelled_ids`, che usa un `QgsSpatialIndex` in Python — `overlay_within` ci metteva oltre 2 minuti su 482 poligoni, l'indice 0,08 s.
- **`tabs/Gis_Time_controller.py`** — `_metti_le_etichette`, `_togli_le_etichette`.
- Test: `tests/utility/test_atlas_labels.py` (20). Misurato sul sito di esempio: 482 poligoni → 38 etichette al livello 24, 19 al livello 12.

### English

New `atlas_labels` module: the unit number bold in a white circle, the elevation **above** the horizontal line of the point symbol, no label ever overlapping (thinning plus a leader line when one has to move), and only the units that are actually visible — a covered unit gets no label. Where the elevation goes was measured, not guessed: the symbol renders above its anchor and its widest row is the horizontal line at −2.7 mm, and label offsets run opposite in sign to marker offsets, so the text sits at −4.2 mm. Visibility uses a `QgsSpatialIndex` in Python: `overlay_within` took over 2 minutes on 482 polygons, the index 0.08 s.

---

## [atlas-overview-5.13.51] — 2026-10-09

### Italiano

**L'inserto della tavola dice dove si è nel mondo** — pyarchinit tag `atlas-overview-5.13.51-alpha` (solo dev), commit `3c6d8e66`.

- **`modules/utility/atlas_overview.py`** (nuovo) — `BASE_MAPS` (`osm`, `satellite`), `DEFAULT_BASE_MAP = "osm"`, `OVERVIEW_HALF_WIDTH = 100_000.0`, `overview_indexes(misure, principale)`, `base_map_uri(kind)`, `base_map_name(kind)`, `overview_window(punto, half_width)`. Le tessere XYZ passano dal provider `wms`.
- **`tabs/Gis_Time_controller.py`** — `_sfondo_e_puntino`, `_prepara_panoramica`, `_butta_via_la_panoramica`. L'inserto più piccolo del layout diventa la panoramica: sfondo OSM o satellite e il **solo puntino** del sito, non il disegno dello scavo.
- Test: `tests/utility/test_atlas_overview.py` (17).
- **Non verificato in questa release**: headless il provider XYZ rende la tessera bianca anche pompando il ciclo di eventi, quindi la resa effettiva delle tessele va guardata in QGIS vero.

### English

New `atlas_overview` module and three controller helpers turn the layout's smallest map frame into a locator inset: an OSM or satellite basemap (XYZ through the `wms` provider) with **only** the site's dot, not the excavation drawing. Headless the XYZ provider renders blank even with the event loop pumped, so the tiles themselves are still to be checked in a real QGIS.

---

## [atlas-scale-5.13.50] — 2026-10-09

### Italiano

**La tavola si riempie e la scala è una scala vera** — pyarchinit tag `atlas-scale-5.13.50-alpha` (solo dev), commit `9ad5c08e`.

- **`modules/utility/atlas_scale.py`** (nuovo) — `NICE_SCALES` (1, 2, 5, 10, 20, 25, 50, 100, 200, 250, 500, …), `nice_scale(denominatore)`, `main_map_index(misure)`, `fitting_extent(box, margin=0.06, …)`.
- **`tabs/Gis_Time_controller.py`** — `_inquadra_tavola`, `_estensione_dei_dati`, `_riquadro_del_sito`. La mappa più grande del layout è quella principale; l'estensione si adatta al foglio e la scala si arrotonda **in su** al valore di scala successivo, così la barra di scala legge un numero vero.
- Le barre di scala avevano `linkedMap() is None` e mostravano «1:1»: ora sono collegate alla mappa principale. Il margine del 6% è stato **togliato** perché spingeva 18,6 oltre 20 e faceva salire la scala a 1:25: inchiostro sul foglio 13,26% → 19,88%.
- Test: `tests/utility/test_atlas_scale.py` (14), +alcuni in `test_atlas_map_and_folder.py`.

### English

New `atlas_scale` module plus three controller helpers: the layout's largest map is the main one, its extent is fitted to the sheet, and the scale is rounded **up** to the next nice value so the scale bar reads a real number. The bars had `linkedMap() is None` and showed «1:1»; they are linked now. The 6% margin was removed because it pushed 18.6 past 20 and raised the scale to 1:25 — ink on the sheet 13.26% → 19.88%.

---

## [atlas-map-extent-5.13.49] — 2026-10-09

### Italiano

**La tavola non esce più bianca; la cartella template si ripopola; le finestre non bloccano il Layout Designer** — pyarchinit tag `atlas-map-extent-5.13.49-alpha` (solo dev), commit `95894d51`.

- **`tabs/Gis_Time_controller.py`** — `generate_images` inquadra ora **tutte** le `QgsLayoutItemMap` del layout (`setFollowVisibilityPreset(False)`, `setKeepLayerSet(False)`, `zoomToExtent(canvas.extent())`): `layoutItemMap` si calcolava e non si usava mai, e la mappa restava sull'inquadratura salvata nel template. Inchiostro sul foglio: 2,74% → 20,98%. Nuovi `_chiedi(titolo, testo, bottoni=None)` e `_informa(titolo, testo)`, modali alla sola finestra (`Qt.WindowModality.WindowModal`), al posto delle statiche `QMessageBox.question`/`information`, che sono modali all'applicazione e toglievano i clic al designer.
- **`modules/utility/pyarchinit_folder_installation.py`** — nuova `restore_missing_from_zip(zip_path, extract_to, prefix) -> int`: rimette solo i membri mancanti sotto il prefisso, senza mai sovrascrivere. `installConfigFile` crea `profile/template` se manca e la ripopola; prima la copia del modello stava dentro `if os.path.exists(template_dir)`.
- Test: `tests/utility/test_atlas_map_and_folder.py` (9). Suite **1072 passati, 0 falliti**.

### English

`generate_images` now frames every `QgsLayoutItemMap` on the canvas extent and stops the layout keeping the template's own layer set — `layoutItemMap` was computed and never used, so sheets drew the extent the template had been saved with. Measured ink on the sheet: 2.74% → 20.98%. New `_chiedi`/`_informa` helpers are window-modal, so the Layout Designer stays usable. New `restore_missing_from_zip` puts back only the missing members of `profile.zip` under a prefix, never overwriting a hand-edited file, and the template folder is created when absent. 1072 passed, 0 failed.

---

## [atlas-prepare-persist-5.13.48] — 2026-10-09

### Italiano

**Le copie preparate si rifanno da sole; il segnaposto del titolo si riempie** — pyarchinit tag `atlas-prepare-persist-5.13.48-alpha`, commit `21b1a425`.

- **`modules/utility/atlas_template.py`** — `to_prepare(folder)`, `ensure_prepared(folder, limit=None)`, `qgis_is_running()`. Quest'ultima evita un **segmentation fault**: `install_dir()` chiama la preparazione e i test lo chiamano senza `QgsApplication`, dove costruire un `QgsPrintLayout` non solleva ma uccide il processo.
- **`modules/utility/pyarchinit_folder_installation.py`** — chiama `ensure_prepared` dopo l'estrazione di `profile.zip`.
- **`tabs/Gis_Time_controller.py`** — sostituisce `{{title}}` nelle etichette (tipo 65641), come già fa `PRINTMAP.py:252`.

### English

`to_prepare` / `ensure_prepared` restore the prepared template copies at startup after the zip extraction, preparing only what is missing; `qgis_is_running()` guards a segfault when no `QgsApplication` exists. The generator now substitutes the `{{title}}` placeholder the generic templates carry.

---

## [atlas-template-prepare-5.13.47] — 2026-10-09

### Italiano

**I modelli generici si preparano per l'atlante del Time Manager** — pyarchinit tag `atlas-template-prepare-5.13.47-alpha` (solo dev), commit `287f219e`.

- **`modules/utility/atlas_template.py`** — nuove `what_to_add(caps) -> list`, `add_items(layout, mancanti) -> int`, `prepare_file(path, out_dir=None) -> str|None`, `prepared_name(path) -> Path`; costante `PREPARED_SUFFIX = " + Time Manager"`. Gli elementi mancanti si aggiungono su una pagina nuova (`QgsLayoutItemPage` + `pageCollection().addPage`), il titolo come `QgsLayoutItemHtml` + `QgsLayoutFrame` con `id="123"`, la matrice come `QgsLayoutItemPicture` con `id="matrix"` e `ZoomResizeFrame`.
- **`scripts/prepare_atlas_templates.py`** (nuovo): giro di una cartella, `--prova` per il giro a vuoto, nessuna sovrascrittura.
- Eseguito sulla cartella dei modelli: 23 preparati, 2 già completi, 0 falliti; tutti riconosciuti completi da `capabilities`.
- Test: `tests/utility/test_atlas_template_prepare.py` (10). Suite **1054 passati, 0 falliti**.

### English

New `what_to_add` / `add_items` / `prepare_file` / `prepared_name` in `atlas_template`, plus `scripts/prepare_atlas_templates.py`, write a prepared copy of a print template beside the original (suffix « + Time Manager», never an overwrite) carrying the «Tavola N» HTML title and the matrix picture on a **new page**, so nothing already in the layout is covered; the picture frame uses `ZoomResizeFrame`. A template without a map is skipped. Run over the templates folder: 23 prepared, 2 already complete, 0 failed, all recognised as complete by `capabilities`. 1054 passed, 0 failed.

---

## [atlas-template-guard-5.13.46] — 2026-10-09

### Italiano

**Il generatore dell'atlante controlla il modello e non torna più indietro in silenzio** — pyarchinit tag `atlas-template-guard-5.13.46-alpha` (solo dev), commit `bfa6c52d`.

- **`modules/utility/atlas_template.py`** (nuovo, puro): `capabilities(xml) -> {"map","title","matrix"}` letto dal testo del `.qpt` senza caricare il layout; `is_usable(caps)` (basta la mappa); `describe_missing(caps, lang="it")`. Costanti `MAP_TYPE = "65639"`, `TITLE_ID = "123"`, `MATRIX_ID = "matrix"`.
- **`tabs/Gis_Time_controller.py`** — `generate_images` controlla il modello prima di partire; titolo e immagine mancanti non abortiscono più (una riga di log invece di `return`); guardia sull'`IndexError` del primo `QgsLayoutItemMap` e su `max_num_id() is None`; `progress.close()` su ogni uscita; esito di `exportToImage` raccolto in `non_scritte` e riportato nel riepilogo; `choose_template` marca ogni modello (✓ / • / ✗) e preseleziona uno completo; `_atlante_in_corso` tiene il timer di debounce fuori dal ciclo.
- Misura: 0 su 25 dei modelli generici distribuiti porta gli id che il generatore pretendeva.
- Test: `tests/utility/test_atlas_template.py` (7, sui `.qpt` veri) e `tests/utility/test_atlas_generator.py` (9, sulle promesse del sorgente). Suite **1044 passati, 0 falliti**. Verificato anche con QGIS avviato: entrambi i modelli esportano una tavola non vuota.

### English

**The atlas generator now checks the template instead of returning silently** — tag `atlas-template-guard-5.13.46-alpha` (dev only). The chooser lists every `.qpt` on disk, but the generator required two items only the Time Manager template carries (`id="123"`, `id="matrix"`); picking another printed one console line and returned, leaving the progress bar open and no sheets — 0 of the 25 shipped generic templates have those ids. New pure module `atlas_template` reports a template's capabilities from its file; the template is validated up front, missing title/picture are skipped rather than fatal, the map item and a `None` max order_layer are guarded, the progress bar closes on every exit, failed exports are collected and reported, the chooser marks each template, and the debounce timer stands aside during generation. Verified against real QGIS: both templates export a non-empty sheet.

---

## [matrix-atlas-fixes-5.13.45] — 2026-10-09

### Italiano

**Punte come poligoni, datazioni dal database, matrice agganciata alla manopola, unità ponte sbiadite** — pyarchinit tag `matrix-atlas-fixes-5.13.45-alpha` (solo dev), commit `fb7a5ed3`.

- **`modules/utility/em_matrix_svg.py`** — nuova `arrow_points(da, a)` e `_punta_svg`; spariti `_MARKERS` e ogni `marker-end`. QGIS rende gli SVG con `QSvgRenderer` (SVG Tiny 1.2), che non conosce `<marker>`: nella tavola dell'atlante le punte sparivano. Nuova costante `OPACITA_FUORI = 0.4`; `_box_svg` emette `class="unit fuori"` e `opacity` per le unità fuori vista.
- **`modules/utility/em_matrix_model.py`** — `Unit.dimmed: bool = False`.
- **`modules/utility/em_matrix_records.py`** — `_bridges(records, visible)`: le posizioni `(area, us)` citate da una unità visibile o che la citano, un salto solo; `model_from_records` le include con `dimmed=True`.
- **`modules/utility/em_matrix_view.py`** — importa `OPACITA_FUORI` dal writer e la applica a forma ed etichetta.
- **`tabs/Gis_Time_controller.py`** — nuove `_record_del_sito(sito)` (+`_RECORD_CACHE`), `_datazioni_del_sito()` (+`_DATAZIONI_CACHE`) e `_modello_matrice(data_list, visible_us_list)`, usata sia dalla vista sia dall'atlante; `set_max_num` non ricollega più `update_datazione` a ogni giro; `_on_debounce_timeout` rifà la matrice dopo aver applicato il filtro. Le tre tabelle in memoria si azzerano all'apertura della finestra.
- Suite **1028 passati, 0 falliti**.

### English

Arrowheads are now explicit polygons rather than SVG `<marker>` elements, because QGIS renders SVG through `QSvgRenderer` (SVG Tiny 1.2) and dropped them in the atlas sheet. `Unit.dimmed` plus `OPACITA_FUORI` draw the one-hop bridge units faded instead of omitting them. In the Time Manager, datings and rows now come from the database (cached per site) instead of from the filtered layer — the filter is applied by a debounce timer, so turning the dial forward left the dating box blank — a `valueChanged` connection remade on every turn is gone, and the matrix redraws when the dial settles, after the filter. View and atlas share `_modello_matrice`. 1028 passed, 0 failed.

---

## [matrix-no-graphviz-5.13.44] — 2026-10-09

### Italiano

**Il Time Manager disegna la matrice senza Graphviz; le frecce in salita sono rosse** — pyarchinit tag `matrix-no-graphviz-5.13.44-alpha` (solo dev), commit `251255e1`+`60b00e0b`+`e92cfa8e`.

- **`modules/utility/em_matrix_records.py`** (nuovo, puro): `model_from_records(records, periods=(), visible=None, title="") -> MatrixModel`, `write_matrix_svg(records, periods, path, visible=None, title="") -> (percorso, modello)`, più `unit_type`, `node_id`, `kind_of` e le costanti `REL_INDEX_KIND` (indice del vocabolario → `(tipo, da girare)`) e `LEGACY_UNITA_TIPO`. Costruisce lo stesso `MatrixModel` del pannello dalle righe di `us_table` invece che da un em.json.
- **`modules/utility/em_matrix_layout.py`** — `Edge.upward: bool`, vero quando la freccia risale le fasce (partenza più in basso dell'arrivo); mai per le simmetriche.
- **`modules/utility/em_matrix_svg.py`** — costante `ROSSO_SALITA = "#C0392B"`, marcatore `freccia-salita`, classe CSS `edge salita`.
- **`modules/utility/em_matrix_view.py`** — importa `ROSSO_SALITA` dal writer: una sorgente sola per il colore.
- **`tabs/Gis_Time_controller.py`** — `_periodi_del_sito(sito)` con `_PERIODI_CACHE`, `_disegna_matrice(data_list, visible_us_list, destinazione)`; la vista usa `MatrixView`, l'atlante `setPicturePath(<svg>)` + `FormatSVG`. Spariti `generate_matrix_3` e il JPEG di `dot` da questa strada.
- Misura sul sito di esempio (51 US, 81 rapporti): `tred`+`dot -Tjpg` ~300 ms e 2,6 MB, contro ~5 ms e 29 KB in processo. Il costo maggiore era però la query US per ogni area × periodo dentro due cicli annidati, a ogni rigenerazione.
- Test: `tests/utility/test_em_matrix_records.py` (19, due dei quali incrociano `REL_INDEX_KIND` con `s3dgraphy.rapporti._REL_INDEX_EDGE_TYPE` e `LEGACY_UNITA_TIPO` con `REPLACEMENTS` della migrazione USV), `tests/utility/test_time_manager_matrix.py` (5), più 3 nell'impaginatore e 2 nel writer. Suite **1012 passati, 0 falliti**.

### English

**The Time Manager draws the matrix without Graphviz; climbing arrows are red** — tag `matrix-no-graphviz-5.13.44-alpha` (dev only). New pure module `em_matrix_records` builds the panel's `MatrixModel` from `us_table` rows instead of an em.json (`model_from_records`, `write_matrix_svg`), reading the relationship vocabulary by index and turning the inverse forms around; two tests cross-check its tables against the library's `_REL_INDEX_EDGE_TYPE` and the USV migration's `REPLACEMENTS`. `Edge.upward` plus `ROSSO_SALITA` give the Extended Matrix convention for arrows that contradict the chronology, from one constant shared by the SVG writer and the Qt view. `Gis_Time_controller` gains `_periodi_del_sito`/`_PERIODI_CACHE` and `_disegna_matrice`; the on-screen view is `MatrixView` and the atlas picture is an SVG. Measured: ~300 ms and 2.6 MB from `tred`+`dot` against ~5 ms and 29 KB in process — though the bigger cost was one US query per area × period, nested, on every regeneration. 1012 passed, 0 failed.

---

## [em-location-edges-5.13.43] — 2026-10-08

### Italiano

**Gli archi `is_in_location` non viaggiano più nell'em.json** — pyarchinit tag `em-location-edges-5.13.43-alpha` (solo dev), commit `c575f44a`+`36690cac`. Chiude il problema della vista Matrix di EMStudio che ammucchiava ogni unità nella prima fascia.

- **`modules/s3dgraphy/sync/graph_projector.py`** — nuova `_drop_location_memberships(graph) -> int`: toglie dal grafo esportato ogni arco `is_in_location` e, dopo, ogni nodo `*NodeGroup` rimasto senza alcun arco. Chiamata da `populate_graph` **fuori** dal blocco igiene, con un proprio `logging.warning`: la passata è portante, non cosmetica.
- **`populate_graph(self, db_path, sito, *, column_properties=False, location_groups=False, **kwargs)`** — nuovo parametro `location_groups`, che rispecchia `column_properties`: a `True` i gruppi di luogo e i loro archi restano nel grafo.
- Diagnosi per bisezione su cinque em.json dello stesso sito in EMStudio 1.6.0-dev.26: con 106, 103 o 52 archi `is_in_location` la matrice collassa; con 0 archi — che i nodi gruppo ci siano o no — le dodici fasce si popolano. Non è l'annidamento dei toponimi, che il datamodel della libreria dichiara lecito (`nodes/group_node.py:131`: `is_in_location (location → location, recursive)`), e non sono i nodi.
- Nessuna perdita: `sito`, `area`, `settore` restano in `data` di ogni unità. Sito di esempio 76 nodi / 420 archi → 70 / 314.
- Test: `tests/sync/test_graph_projector_multisite.py` fissa il nuovo default (4 prove nuove); `test_toponym_chain.py`, `test_locationnodegroup_projection.py` e `test_graph_projector_groups.py` chiedono ora `location_groups=True`. Suite **982 passati, 0 falliti**.

### English

**`is_in_location` edges no longer travel in the em.json** — tag `em-location-edges-5.13.43-alpha` (dev only). New `_drop_location_memberships(graph)` strips every `is_in_location` edge from the exported graph and then any `*NodeGroup` node left with no edge; `populate_graph` gains `location_groups=False`, mirroring `column_properties`, and calls the pass outside the silent hygiene block with its own warning. Bisection over five em.json files of the same site in EMStudio 1.6.0-dev.26: 106, 103 or 52 such edges all collapse the Matrix view into the first band; zero edges — with or without the group nodes — populates all twelve. Not the nested toponym chain (which the library datamodel declares legal) and not the nodes: the edges. Nothing is lost, since `sito`, `area` and `settore` already live in each unit's `data`. Sample site 76/420 → 70/314. 982 passed, 0 failed.

---

## [em-matrix-media-zoom-5.13.42] — 2026-10-08

### Italiano

**La scheda della matrice mostra i media dell'unità e porta sulla sua geometria** — pyarchinit tag `em-matrix-media-zoom-5.13.42-alpha` (solo dev), commit `1e952df5`+`6faa6ed1`.

- **`modules/utility/em_matrix_links.py`** (nuovo, senza Qt e senza QGIS): `unit_identity` (le chiavi con cui si ritrova la riga, vuote per ciò che non è una riga della scheda), `resolve_id_us` (per `node_uuid`, poi per il vincolo unico `(sito, area, us, unita_tipo)`, infine senza il tipo), `media_for_unit` → `MediaRef(id_media, name, thumb_file, original_file)` con `LEFT JOIN media_thumb_table` e filtro su `entity_type`/`table_name`, `pick_feature_expression` / `candidate_layers` (i layer dal più preciso: `id_us` → `sito`/`area`/`us` → `scavo_s`/`area_s`/`us_s`), `merge_boxes` / `padded_box` / `find_unit_extent`. Costanti: `MAX_MEDIA = 24`, `FIELD_SETS`.
- **`modules/utility/em_matrix_map.py`** (nuovo): `project_layers` (dall'albero della legenda, non da `mapLayers()`), `zoom_to_unit(iface, unit, connection=None, *, layers=None, margin=MARGIN) -> (bool, str)`, con riproiezione via `QgsCoordinateTransform` e allargamento dove la geometria è piatta. Il progetto si legge e non si cambia. Costanti `MARGIN = 0.15`, `MINIMUM_SPAN = 5.0`.
- **`modules/s3dgraphy/em_matrix_panel.py`**: `open_in_panel(..., conn_str=None)`, più `remember_connection`, `media_for`, `can_zoom`, `zoom_to`, `thumb_base`, `thumbs_are_remote`; striscia delle anteprime e pulsante «Zoom sulla geometria» nella colonna di destra.
- Il database del progetto si apre con SQLAlchemy e si chiude subito: nessuna dipendenza da `s3dgraphy.sync._db_handle._resolve_db_handle` (dove la libreria non è importabile, media e zoom tacevano senza dirlo).
- Suite **978 passati, 0 falliti**. Tutorial 01 e 11 in dieci lingue. 35 test nuovi (`tests/sync/test_em_matrix_links.py`, `tests/sync/test_em_matrix_map.py`) più 8 nel pannello.

### English

**The matrix record shows the unit's media and leads to its geometry** — tag `em-matrix-media-zoom-5.13.42-alpha` (dev only). Two new Qt-free, QGIS-free modules: `em_matrix_links` (resolve the `us_table` row by `node_uuid` then by the unique constraint, list its media with thumbnails, build the layer expression, rank candidate layers, merge and pad extents) and `em_matrix_map` (`project_layers`, `zoom_to_unit` with reprojection; reads the project, never changes it). `em_matrix_panel.open_in_panel` takes `conn_str`; the right-hand column gains a thumbnail strip and a zoom button enabled only for SU records. Nothing new enters the em.json. 978 passed, 0 failed.

---

## [room-epochs-5.13.41] — 2026-10-08

### Italiano

**La consegna alla stanza porta anche la cronologia** — tag `room-epochs-5.13.41-alpha`, commit `b658932d`. Le statistiche di una stanza appena consegnata dicevano `by_epoch: []`.

- **`modules/s3dgraphy/room/site_rows.py`**: `load()` restituisce ora **quattro** valori — `(units, relationships, periods, problems)` — e legge `periodizzazione_table`; una tabella assente finisce fra i problemi e non blocca la consegna.
- **`modules/s3dgraphy/room/us_ops.py`**: `epoch_id(sito, periodo, fase)` = `stable_id(ORIGIN, "epoch", …)`, `ops_for_epochs(periods, …)` (`add_node` di tipo `EpochNode` con `start_time`/`end_time`), `ops_for_unit_epochs(units, known, epochs_known, …)` (`has_first_epoch` + `survive_in_epoch`), `deliver(units, relationships=(), lang=None, periods=())`. Corretto `UNIT_TYPES["USVB"]` → `USVn`.
- Misura sul sito di esempio: 129 operazioni → **229** (12 epoche, 44 + 44 archi).

### English

Room delivery now carries the chronology: `site_rows.load()` returns four values and reads `periodizzazione_table`; `us_ops` gains `epoch_id`, `ops_for_epochs`, `ops_for_unit_epochs`, and `deliver` takes `periods`. Sample site: 129 ops → 229, twelve epochs. `UNIT_TYPES["USVB"]` corrected to `USVn`.

---

## [em-epoch-span-5.13.40] — 2026-10-08

### Italiano

**Ogni unità dice fino a dove sopravvive** — tag `em-epoch-span-5.13.40-alpha`, commit `b7ccc3e6`.

- **`modules/s3dgraphy/sync/graph_projector.py`**: `_close_epoch_spans(graph)` aggiunge `survive_in_epoch` verso la **propria** prima epoca quando la scheda non dichiara il periodo finale — solo per le unità fisiche (`isinstance(n, StratigraphicNode)`: il datamodel lo rifiuta da un estrattore). La SELECT di `_apply_pyarchinit_attributes` legge anche `periodo_finale`, `fase_finale`. Sito di esempio: 51 `has_first_epoch`, **45** `survive_in_epoch` (erano 2).
- Tolto l'avviso della 5.13.36 sul periodo finale: il consiglio che dava era sbagliato.

### English

`graph_projector._close_epoch_spans` adds `survive_in_epoch` to the unit's own first epoch when the sheet declares no final period, physical units only. Sample site: 45 such edges instead of 2. The 5.13.36 warning is gone — its advice was wrong.

---

## [em-matrix-harris-5.13.39] — 2026-10-08

### Italiano

**La matrice si apre come una matrice di Harris** — tag `em-matrix-harris-5.13.39-alpha`, commit `11defc81`.

- **`modules/utility/em_matrix_layout.py`**: ascisse dal metodo mediano di `dot` (`_assign_x`), riduzione dell'incrocio per baricentro (`_order_within_ranks`), gruppi di uguaglianza con union-find sulle relazioni simmetriche (`_equality_groups`) che contano come una unità sola nell'incolonnamento, instradamento con `_STACCO = 14` e quattro punti per le simmetriche.
- **`modules/utility/em_matrix_svg.py`** / **`em_matrix_view.py`**: l'uguaglianza come due linee orizzontali senza punta (`<g class="edge equality">`), il legame di continuità più marcato e scuro.

### English

Layout rewritten to read like a Harris matrix: `dot`'s median x assignment, barycentre crossing reduction, equality groups (union-find over symmetric relations) ranking as a single unit, and a four-point route drawn as two horizontal lines without arrowheads. The continuity link is drawn heavier and darker.

---

## [em-matrix-room-5.13.38] — 2026-10-08

### Italiano

**Il pannello dà lo spazio alla matrice** — tag `em-matrix-room-5.13.38-alpha`, commit `44fcc0a8`.

- **`modules/s3dgraphy/em_matrix_panel.py`**: `setSizes([1000, 300])` e `setMaximumWidth(380)` sulla scheda — il divisore le dava due terzi e la matrice restava una colonnina; `remember_units` / `details_for` a livello di modulo, perché la chiusura che mostra la scheda si aggancia una volta sola e riusando il pannello su un secondo sito mostrava per sempre i dati del primo.
- **`modules/utility/em_matrix_layout.py`** / **`em_matrix_model.py`** / **`em_matrix_svg.py`** / **`em_matrix_view.py`**: avvolgimento dei livelli affollati, tolleranza sui campi scritti male, caratteri di controllo tolti dall'SVG, tetto di 40 Mpx sul PNG.

### English

The splitter gave the record pane two thirds of the width and squeezed the matrix into a column: fixed with explicit sizes. The current site's units moved to module level, since the closure that fills the record is connected once and reusing the panel on a second site kept showing the first one's data.

---

## [em-matrix-panel-5.13.37] — 2026-10-08

### Italiano

**«Vedi la matrice»: l'Extended Matrix disegnata dentro QGIS, dall'em.json** — pyarchinit tag `em-matrix-panel-5.13.37-alpha` (solo dev). Chiesto da Enzo dopo aver misurato che la pagina per-stanza del nodo chiede di accedere e quindi non può fare da visualizzatore.

- **`modules/utility/em_matrix_model.py`** (nuovo): legge un em.json (percorso o dizionario) in unità, epoche e rapporti stratigrafici. Forma e colori vengono da `em_visual_rules.json` della libreria vendorizzata, la simbologia canonica dell'EM, con una tabella di alias perché i nostri `node_type` sono `document`/`extractor`/`combiner`/`property` mentre le regole li chiamano DOC/EXT/COMB/PROP. Si disegna chi è una riga di `us_table` o chi partecipa a un rapporto. Il contratto d'errore è uno solo, `ValueError` con una frase: le forme strutturalmente illeggibili rifiutano, un campo scritto male si tollera e finisce negli avvisi.
- **`modules/utility/em_matrix_layout.py`** (nuovo, puro): ogni unità nella fascia dell'epoca in cui è nata, la più recente in cima; il livello dentro la fascia dalla stratigrafia; le simmetriche non spingono giù nessuno; un ciclo non blocca l'incolonnamento. **Riduzione transitiva** come il `tred` di Graphviz sul solo disegno (93 rapporti → 59 sul sito di esempio), **mai dentro un gruppo fortemente connesso** — Tarjan iterativo: in un anello ogni arco ha una strada alternativa e toglierlo cancellerebbe un rapporto vero (Critical della review). I livelli affollati vanno a capo: 2456 × 6258 invece di 103892 × 186 sul caso Ventena (1311 US).
- **`modules/utility/em_matrix_svg.py`** (nuovo, puro): writer SVG senza dipendenze, usato dall'utente e dai test — un disegno si prova solo se è testo. Frecce sui rapporti, legame di continuità distinto, caratteri di controllo tolti.
- **`modules/utility/em_matrix_view.py`** (nuovo): `QGraphicsView` sullo stesso impaginato; rotella, doppio clic, clic che emette l'id; SVG dal writer puro; PNG che abbassa da sé la scala sotto i 40 milioni di pixel.
- **`modules/s3dgraphy/em_matrix_panel.py`** (nuovo) + voce di menu + bottone nella finestra di export: un pannello per sessione, chiuso in `unload()`; le unità del sito corrente vivono nel modulo e non nella chiusura, che si aggancia una volta sola.
- Review indipendente prima del tag: 1 Critical + 5 Important, tutti chiusi con prova. Suite **902 passati, 0 falliti**. Tutorial in dieci lingue.

### English

**"See the matrix": the Extended Matrix drawn inside QGIS, from the em.json** — tag `em-matrix-panel-5.13.37-alpha` (dev only). Four new modules (the first three pure and tested headless): a reader that turns an em.json into units/epochs/relations with the canonical EM symbology from the vendored library's rules; a pure layout putting each unit in the band of the epoch it was created in, with transitive reduction on the drawing only and never inside a strongly connected component (the review's Critical: a four-unit loop lost all four edges); a dependency-free SVG writer with arrowheads and a distinct continuity link; a QGraphicsView on the same layout. No EMStudio, no node, no web engine, no Graphviz, no network. 1 Critical + 5 Important from the pre-tag review, all closed with tests. 902 passed, 0 failed.

---

## [em-fidelity-5.13.35] — 2026-10-08

### Italiano

**em.json fedele: un sito, la classe dichiarata, la stratigrafia leggibile** — pyarchinit tag `em-fidelity-5.13.35-alpha` (solo dev). Nata da quello che Enzo ha visto nella matrice del demo in EMStudio.

- **`modules/s3dgraphy/sync/graph_projector.py`** — `_site_filtered_importer` passa `filters={'sito': …}` all'importer SQLite della libreria, che non lo riceveva mai: un export di un sito leggeva tutta `us_table` e, siccome l'etichetta del nodo non contiene il sito, due siti con la stessa numerazione si fondevano su un nodo solo (210 unità / 342 documenti / 132 epoche → **51 / 87 / 24**). La via PostgreSQL il sito lo passava già.
- `_retype_nodes_from_unita_tipo` + `_become`: ogni riga prende la classe che il suo `unita_tipo` dichiara (`USVs`, `USVn`, `SF`, `BR`, e le classi paradato per `property`/`DOC`/`Extractor`/`Combinar`), riassegnando `__class__` senza toccare archi né indici. Si canonicalizza **prima** di scegliere, così `SE` (tedesco di US) non diventa `StratigraphicEventNode`. `LEGACY_UNITA_TIPO` (USVA→USVs, USVB/USVC→USVn) è la terza copia della stessa mappa, ora sotto test con le altre due.
- `_drop_column_property_nodes` (nuovo, attivo di default; `column_properties=True` per riaverli), `_merge_checklist_documents`, `_drop_empty_property_nodes`, `_drop_paradata_of_paradata`, `_downgrade_edges_towards_paradata`: il file del demo passa da **462 nodi / 683 archi a 76 / 377**, zero avvisi, 45 unità su 12 epoche.
- **`modules/utility/rapporti_entries.py`** (nuovo): `rapporto_target` / `rapporto2_target` leggono le voci dei rapporti nei formati corto e lungo, che convivono nello stesso database. Chiude il crash «list index out of range» di `tabs/Interactive_matrix.py`.
- **`scripts/migrations/_2026_05_us_vocabulary_alignment_lib.py`**: la migrazione riscrive i codici USV anche in `rapporti`/`rapporti2`, solo dove un codice può stare (riferimento all'unità e colonna del tipo), mai nel testo libero; celle illeggibili intatte e contate a parte.
- **`modules/s3dgraphy/em_studio_installer.py`** (nuovo): release GitHub (solo pre-release, `/releases/latest` dà 404), artefatto per piattaforma, sha256 dichiarato verificato, quarantena macOS tolta, installazione in `<home pyArchInit>/tools/EMStudio`.
- `modules/s3dgraphy/s3dgraphy_dot_bridge.py`: formato JSON = em.json dalla stessa funzione del menu; `read_graph_for_import` sceglie il lettore dall'estensione; via le opzioni yEd morte.
- `modules/s3dgraphy/room/room_panel.py`: `web_view_class()` — WebEngine → WebKit → browser.
- Review indipendente prima del tag: 1 Critical (import mancante di `rapporto2_target`) e 5 Important, tutti chiusi con test. Suite: **819 passati, 0 falliti** (chiusa la fixture che lasciava `PYARCHINIT_HOME` sporca e faceva cadere dieci prove dei PDF).

### English

**Faithful em.json: one site, the declared class, readable stratigraphy** — tag `em-fidelity-5.13.35-alpha` (dev only). The site filter now reaches the library's SQLite importer (210/342/132 → 51/87/24 units/documents/epochs); every row gets the class its `unita_tipo` declares, canonicalised first so the German `SE` is not a stratigraphic event; the per-column property cloud, duplicate checklist documents and paradata-of-paradata are gone (462 nodes/683 edges → 76/377, zero warnings). New `modules/utility/rapporti_entries.py` fixes the "list index out of range" matrix crash by reading both live relationship formats. The USV migration now rewrites the record columns too, only where a code can sit. New `em_studio_installer.py` installs EMStudio per platform with sha256 verification. The export window speaks em.json both ways; the room panel falls back to Qt WebKit. Pre-tag review: 1 Critical + 5 Important, all closed with tests. 819 passed, 0 failed.

---

## [forward-edges-5.13.34] — 2026-10-07

### Italiano

**Projector: una relazione = un arco diretto** — pyarchinit tag `forward-edges-5.13.34-alpha` (solo dev). `_build_rapporti_edges` piega i tipi inversi di `parse_rapporti` (`is_overlain_by`→`overlies`, `is_cut_by`→`cuts`, `is_filled_by`→`fills`, `is_abutted_by`→`abuts`, `is_leaned_on_by`→`leans_on`, `is_before`→`is_after`) nel tipo diretto con gli estremi scambiati; le simmetriche (`equals`, `bonded_to`, `has_same_time` + grafie vecchie) viaggiano in orientamento canonico, così la dichiarazione dai due lati collassa su un id. Demo: 764→683 archi; em.json senza tipi inversi (avviso datamodel di EMStudio risolto). Test: +2 projector, +1 rilettura file; suite sync 518 passati.

### English

**Projector: one relationship = one forward edge** — tag `forward-edges-5.13.34-alpha` (dev only). Inverse parse types fold into forward with swapped endpoints; symmetric types travel in canonical orientation so two-sided declarations collapse. Demo: 764→683 edges; datamodel-clean em.json. 518 passed.

---

## [site-epochs-5.13.33] — 2026-10-07

### Italiano

**Projector: viaggiano solo le epoche del sito** — pyarchinit tag `site-epochs-5.13.33-alpha` (solo dev). Scoperto da Enzo aprendo il demo in EMStudio (57 epoche in 10 lingue, 483 sovrapposizioni segnalate).

- **`modules/s3dgraphy/sync/graph_projector.py`** (`_prune_foreign_site_nodes`): le EpochNode con firma dell'importer `epoch::<altro sito>::p::f` entrano nel drop; la spazzata degli orfani (PropertyNode/EpochNode/…) itera **fino al punto fisso** così le date orfanate cadono in cascata. Demo: 507→462 nodi, 950→764 archi.
- Test nuovi: `test_only_the_sites_epochs_travel` (multisite), `test_the_file_carries_only_the_sites_epochs` (rilettura em.json). Suite sync: 515 passati, 0 falliti.

### English

**Projector: only the site's epochs travel** — tag `site-epochs-5.13.33-alpha` (dev only). Found by eye in EMStudio on the demo DB. Foreign-signed epochs (`epoch::<other site>::p::f`) now pruned by name; the orphan sweep runs to a fixpoint so trailing dates cascade. Demo: 507→462 nodes, 950→764 edges. 515 passed.

---

## [room-panel-5.13.32] — 2026-10-07

### Italiano

**B2: la stanza dentro pyArchInit (pannello web del nodo)** — pyarchinit tag `room-panel-5.13.32-alpha` (solo dev).

- **`modules/s3dgraphy/room/room_panel.py`** (nuovo): `open_in_panel(iface, url, title) -> bool` (QDockWidget + QWebEngineView via `tabs/DemPlotDialogs._import_qt_webengine`, Qt5/Qt6; un pannello per sessione con `PANEL_OBJECT_NAME` fisso e `findChild`; False = WebEngine assente/non avviabile, mai un raise); `close_panel(iface)` per `unload()`.
- **`room_client.room_work_url(server, room)`**: l'indirizzo stabile per-stanza — `/em/work/?room=` dietro Caddy, **`/work/?room=` sul nodo nudo** (le pagine-verbo sono montate in cima: `/rooms/work/` risponde 200 ma è una shell senza asset — colto dalla review pre-tag, il test vivo ora verifica anche `../rooms/rooms.js` → 200); id quotato, mai eccezioni su nodo muto.
- **`pyarchinitPlugin._open_rooms_door`**: stanza configurata → pannello sulla stanza; senza → porta del nodo; ripiego browser + avviso neutro in messageBar; dock chiuso in `unload()`.
- Test: +2 client, +5 guardie pannello (mai istanze WebEngine), +1 vivo con verifica asset. Tutorial it/en/pt/ro/el. Suite `tests/sync`: 513 passati, 0 falliti.

### English

**B2: the room inside pyArchInit (the node's web panel)** — tag `room-panel-5.13.32-alpha` (dev only). New `room_panel.py` (reusable WebEngine dock, False when absent), `room_work_url` (per-room stable address, `/work/` on a bare node — the pre-tag review caught `/rooms/work/` answering 200 as an asset-less shell; the live test now checks assets too), menu rewired with browser fallback, dock closed on unload. 513 passed.

---

## [room-polish-5.13.31] — 2026-10-07

### Italiano

**Stanza: i 7 minor della review chiusi** — pyarchinit tag `room-polish-5.13.31-alpha` (solo dev).

- **`modules/s3dgraphy/room/room_client.py`**: `_do_http(…, timeout)` con `TIMEOUT=30` (pagine ops) e `PROBE_TIMEOUT=5` (`_probe_http`, default di `preflight`/`rooms_door`); `_deliver_ops` ri-pagina sul **413** alla taglia nel detail del server (la pagina respinta non era applicata) e, su un HTTPError a metà lotto, riporta quante op erano già arrivate; nuovo `token_in_the_clear(settings) -> bool`.
- **`modules/s3dgraphy/room/us_ops.py`**: `_sid_part` — `|` e `\` scappati nelle parti di `stable_id` (niente collisioni «S|1»/«2» vs «S»/«1|2»).
- **`pyarchinitPlugin.py`** (`_run_room_delivery`): consegna in **`QgsTask.fromFunction`** (esito al completamento, GUI mai bloccata); campi nodo/stanza in sola lettura quando `STRATIGRAPH_SERVER_URL`/`STRATIGRAPH_ROOM_ID` sono impostate (tooltip con la variabile); conferma prima di mandare un token su `http://` non locale.
- Test: +8 (`test_room_client.py` 17, `test_room_us_ops.py` 18). Suite `tests/sync`: 474 passati, 0 falliti, 1 xfail, 7 errori ambientali preesistenti.

### English

**Room: the review's 7 deferred minors closed** — tag `room-polish-5.13.31-alpha` (dev only). Delivery in a `QgsTask`; probes at 5 s; adaptive re-paging on 413; landed-count on mid-delivery refusals; `token_in_the_clear` confirmation; env-locked read-only fields; pipe-safe `stable_id` parts; HTTPError branch pinned by tests.

---

## [room-delivery-5.13.30] — 2026-10-07

### Italiano

**Consegna di un sito a una stanza StratiGraph (C) + porta del nodo (B2 minimo)** — pyarchinit tag `room-delivery-5.13.30-alpha` (solo dev).

- **`modules/s3dgraphy/room/`** (nuovo pacchetto): `us_ops.py` — adapter puro riga→op: `unit_id = stable_id("pyarchinit","us",sito,area,us)`, `edge_id = source__edge_type__target` (convenzione EMStudio), `UNIT_TYPES` + `KIND_OF_CODE` (USM/WSU → US+`stratigraphic_kind`) + `canonical_unita_tipo` (SU/SE/UE/ΣΜ → US), `INVERSE_TO_FORWARD` (gli inversi si piegano nel tipo diretto: una relazione = un arco), ops via `crdt.make_op` con `data.lang`; `site_rows.py` — `load(conn_str, sito) -> (units, relationships, problems)`, rapporti dalla colonna testuale una voce per volta; `room_client.py` — `NodeSettings` (env > QSettings, token SOLO env), `preflight`/`_require_identity` (base `/em` auto-risolta), `_deliver_ops` (pagine ≤1000, refused-in-200), `deliver_site(conn_str, sito, settings, http, lang) -> Outcome` (`a_repeat`, `summary()`), `rooms_door`.
- **`pyarchinitPlugin.py`**: azioni `actionRoomDelivery` («Consegna sito alla stanza…», dialogo nodo/stanza/token mai persistito) e `actionRoomOpen` («Apri il nodo (stanze)…»); rimozione in `unload()`.
- Test: `test_room_us_ops.py` (17), `test_room_client.py` (10, nodo finto iniettabile), `test_room_delivery_live.py` (2, skip senza nodo). Collaudo misurato: 129/129 poi 44 fuse + 85 «già presenti»; EN = IT (36 SU canonicalizzate). Review indipendente pre-tag: 2 Critical + 4 Important corretti nella stessa release. Tutorial it/en/pt/ro/el; spec aggiornata (addendum C).

### English

**Delivering a site to a StratiGraph room (C) + the node's door (minimal B2)** — tag `room-delivery-5.13.30-alpha` (dev only). New `modules/s3dgraphy/room/` package (pure adapter with stable ids, EMStudio edge-id convention, inverse folding, localized-code canonicalization, `crdt.make_op` + `data.lang`; textual-rapporti reader returning problems; REST client with `/em` auto-resolution, ≤1000-op pages, refused-in-200, token only from env), two menu actions, live tests that skip without a node. Measured: 129/129 then 44 merged + 85 already-there; English DB = Italian DB. Independent pre-tag review: 2 Critical + 4 Important fixed in the same release.

---

## [em-export-polish-5.13.29] — 2026-10-07

### Italiano

**em.json: i 5 minor della review chiusi** — pyarchinit tag `em-export-polish-5.13.29-alpha` (solo dev).

- **`modules/s3dgraphy/em_export.py`**: nuovo `_find_emstudio_executable()` (PATH + percorsi installer); `open_in_emstudio` su Windows/Linux lancia SOLO un EMStudio trovato (mai più `os.startfile`/`xdg-open` → editor associato con esito True); nuovo `_claim_path(path, site)` — un file per sito (`active_graph_id` come proprietario, suffisso sha1[:8] per il sito diverso).
- **`pyarchinitPlugin.py`**: `unload()` rimuove `actionEmExport` e tutte le voci del menu Migrazioni (duplicazione al reload).
- **`scripts/s3dgraphy_sync.py`, `scripts/import_yed_graphml.py`**: specchio `PYARCHINIT_WORKSPACE_DIR` ← data home.
- Tutorial `el/01_configurazione.md`: sezione em.json. Test: +3 em_export, +1 workspace guard. Suite sync: 465/0/1 xfail.

### English

**em.json: the review's 5 deferred minors closed** — tag `em-export-polish-5.13.29-alpha` (dev only). Honest opener on Windows/Linux (found EMStudio executable or False), one file per site (`_claim_path`), clean plugin reload (menu entries removed in `unload()`), standalone CLIs mirror the data home, Greek tutorial section.

---

## [one-bridge-fixes-5.13.28] — 2026-10-07

### Italiano

**Review finale del ponte: matrix nell'em.json, pin dev40 agli utenti** — pyarchinit tag `one-bridge-fixes-5.13.28-alpha` (solo dev). Commit dev `ce6314a8`.

- **`modules/s3dgraphy/em_export.py`**: `export_site` costruisce il grafo con `GraphProjector` del plugin (prima: importer grezzo → zero archi stratigrafici nel file); specchia `kind` dei gruppi in attributes (l'exporter em.json non serializza `LocationNodeGroup.kind`); ogni guasto interno → `EmExportError`; avvisi projector+rilettura nel valore di ritorno.
- **`modules/utility/version_pins.py`** (nuovo): `pin_satisfied(spec, installed)` — uguaglianza `packaging` per `==`, floor per `>=`; `check_required_packages` (`__init__.py`) delega il ramo `==` (prima: tolleranza di sola major → dev9 passava per dev40).
- **`modules/s3dgraphy/sync/graph_projector.py`**: nuovo passo `_prune_foreign_site_nodes` (su SQLite l'importer legge tutta us_table; via i nodi non reclamati + decorazione orfana).
- **`modules/s3dgraphy/s3dgraphy_dot_bridge.py`**: rimossi il checkbox GraphML e il blocco «Group US by»/«Primary dimension» dal dialogo d'export; import relativi morti → assoluti (anche `pyarchinitPlugin.py` ×6, `qfield_importer.py`).
- Test nuovi: `tests/sync/test_graph_projector_multisite.py`, `tests/utility/test_version_pins.py`, +5 in `test_em_export.py`, +3 guardie in `test_one_bridge_shim.py`. Suite `tests/sync`: 462 passati, 0 falliti, 1 xfail.

### English

**Final review of the bridge: the matrix travels in em.json, the dev40 pin reaches users** — pyarchinit tag `one-bridge-fixes-5.13.28-alpha` (dev only).

- **`em_export.export_site`** builds the graph with the plugin's `GraphProjector` (was: raw importer → zero stratigraphic edges in the file); mirrors group `kind` into attributes; wraps every internal failure as `EmExportError`; returns projector+read-back warnings.
- **`modules/utility/version_pins.py`** (new): exact-pin equality; `check_required_packages` delegates its `==` branch (was: major-only tolerance).
- **`graph_projector._prune_foreign_site_nodes`**: one site per projection on SQLite.
- **`s3dgraphy_dot_bridge`**: GraphML checkbox and the group-by UI removed from the export dialog; dead relative imports → absolute.
- New tests: multisite projection, version pins, +5 em_export, +3 shim guards. `tests/sync`: 462 passed, 0 failed, 1 xfailed.

---

## [one-bridge-closing-5.13.27] — 2026-10-07

### Italiano

**Ponte unico, chiusura (A5)** — pyarchinit tag `one-bridge-closing-5.13.27-alpha` (solo dev). Commit dev `56556232`.

- **75 file ricablati**: `modules.s3dgraphy.sync.<modulo migrato>` → `s3dgraphy.sync.<modulo>` (e `rapporti` → `s3dgraphy.rapporti`) in tabs/, modules/, gui/, scripts/, `pyarchinitPlugin.py` e tests/.
- **`modules/s3dgraphy/sync/__init__.py`**: rimosso lo shim `sys.modules`; re-export (`DbHandle`, `ConflictResolver`, `IngestResult`, `VocabProviderCore`, vocab types…) ora dalla libreria; vocabolario continuità innestato con import diretti. Il pacchetto contiene solo: `graph_projector` (wrapper), `graph_ingestor`, `continuity_generator`, `paradata_edge_resolver`, `vocab_provider`.
- Guardie: `test_no_plugin_file_imports_the_vendored_path_for_migrated_modules`, `test_the_old_import_path_is_dead`, `test_the_library_modules_come_from_ext_libs`.
- Spec `2026-10-07-one-bridge-s3dgraphy-design.md`: Status → **Shipped (A+B1)**.
- Suite `tests/sync`: 456 passati, 0 falliti, 1 xfail, 7 errori ambientali preesistenti.

### English

**One bridge, closing (A5)** — pyarchinit tag `one-bridge-closing-5.13.27-alpha` (dev only).

- **75 files rewired**: `modules.s3dgraphy.sync.<migrated>` → `s3dgraphy.sync.<module>` (`rapporti` → `s3dgraphy.rapporti`) across the plugin and tests.
- **`modules/s3dgraphy/sync/__init__.py`**: `sys.modules` shim removed; re-exports now come from the library; continuity vocabulary grafted with direct imports. The package holds only the pyArchInit layer.
- Guards: no plugin file imports the vendored path for migrated modules; the old path is dead; library modules come from `ext_libs`.
- Spec status → **Shipped (A+B1)**.
- `tests/sync` suite: 456 passed, 0 failed, 1 xfailed, 7 pre-existing environmental errors.

---

## [graphml-retire-5.13.26] — 2026-10-07

### Italiano

**L'export GraphML va in pensione (A4)** — pyarchinit tag `graphml-retire-5.13.26-alpha` (solo dev). Commit dev `56804d58`.

- **CANCELLATO `modules/s3dgraphy/sync/graphml_writer.py`** (`export_graphml`, `ExportResult`, `EmptyGraphError`, `GraphMLExportError`, `_embed_pyarchinit_data_keys`, `_apply_yef_fan_out`, `_inject_group_folders`…): il formato di lavoro è em.json (`modules/s3dgraphy/em_export.py`, 5.13.25), il visualizzatore EMStudio.
- **`scripts/s3dgraphy_sync.py`**: rimosso il sottocomando `export` e `cmd_export`; `import` e `paradata` invariati.
- **`modules/s3dgraphy/s3dgraphy_dot_bridge.py`**: `export_integrated_matrix` non accetta più `'graphml'` nei `formats` (default ora `['dot', 'json']`); DOT e json invariati.
- **`tests/sync/_projected_graphml.py`** (nuovo): fabbrica dei file proiettati per i test d'import (`export_projected`, `_embed_pyarchinit_data_keys` trasferito dal writer).
- Import una tantum da yEd: INTATTO (`populate_list`, `sql_apply_groups`, walker cartelle). Guardia: `test_the_graphml_writer_is_gone`.
- Test: 10 file cancellati, 7 ripuntati/potati; suite `tests/sync` 453 passati, 0 falliti, 1 xfail (serializzatore rapporti ≠ identità: materiale s3Dgraphy#25).

### English

**The GraphML export retires (A4)** — pyarchinit tag `graphml-retire-5.13.26-alpha` (dev only).

- **DELETED `modules/s3dgraphy/sync/graphml_writer.py`**: the working format is em.json (`modules/s3dgraphy/em_export.py`, 5.13.25), the viewer EMStudio.
- **`scripts/s3dgraphy_sync.py`**: `export` subcommand and `cmd_export` removed; `import` and `paradata` unchanged.
- **`modules/s3dgraphy/s3dgraphy_dot_bridge.py`**: `export_integrated_matrix` no longer accepts `'graphml'` (default now `['dot', 'json']`); DOT and json unchanged.
- **`tests/sync/_projected_graphml.py`** (new): projected-file fabric for import tests (`export_projected`, `_embed_pyarchinit_data_keys` moved from the writer).
- One-time yEd import: UNTOUCHED (`populate_list`, `sql_apply_groups`, folder walker). Guard: `test_the_graphml_writer_is_gone`.
- Tests: 10 files deleted, 7 repointed/trimmed; `tests/sync` suite 453 passed, 0 failed, 1 xfailed (rapporti serializer ≠ identity: s3Dgraphy#25 material).

---

## [em-export-5.13.25] — 2026-10-07

### Italiano

**Extended Matrix: esporta il sito in em.json e aprilo in EMStudio** — pyarchinit tag `em-export-5.13.25-alpha` (solo dev). Commit dev `e9b0b510`, `e41a14e6`, `47fecbb4`.

- **`modules/s3dgraphy/em_export.py`** (nuovo, puro Python, niente Qt): `export_site(connection_url, site, out_dir) -> (path, n_nodes, n_edges, warnings)` — grafo via `PyArchInitImporter(connection_url=…, mapping_name="pyarchinit_us_mapping", filters={"sito": site})`, scrittura `export_emjson`, **rilettura di verifica** `import_emjson` (nodi/archi devono tornare uguali); `emjson_available() -> bool`; `site_filename(site) -> str` (qualunque scrittura Unicode, fallback `sito`); `open_in_emstudio(path, runner=subprocess.run) -> bool` (mai un'eccezione; macOS `open -a`, Windows `os.startfile`, Linux `xdg-open`); `EmExportError(RuntimeError)` con messaggi per l'utente.
- **`pyarchinitPlugin.py`**: azione `actionEmExport` («Extended Matrix → Esporta sito in em.json…») registrata in `_init_migrations_menu`; handler `_run_em_export` (lista SITE da `query_bool`, `QInputDialog.getItem`, export in `<home>/pyarchinit_EM_folder`, domanda EMStudio, link releases se assente).
- Test: `tests/sync/test_em_export.py` (7). Tutorial `01_configurazione.md` it/en/pt/ro.

### English

**Extended Matrix: export the site to em.json and open it in EMStudio** — pyarchinit tag `em-export-5.13.25-alpha` (dev only).

- **`modules/s3dgraphy/em_export.py`** (new, pure Python, no Qt): `export_site(connection_url, site, out_dir) -> (path, n_nodes, n_edges, warnings)` — graph via `PyArchInitImporter`, written with `export_emjson`, **verification re-read** with `import_emjson`; `emjson_available()`; `site_filename()` (any Unicode script); `open_in_emstudio(path, runner=…)` (never raises); `EmExportError(RuntimeError)` with user-worded messages.
- **`pyarchinitPlugin.py`**: `actionEmExport` action registered in `_init_migrations_menu`; `_run_em_export` handler (SITE list, site picker, export into `<home>/pyarchinit_EM_folder`, EMStudio question, releases link when missing).
- Tests: `tests/sync/test_em_export.py` (7). Tutorials `01_configurazione.md` it/en/pt/ro.

---

## [one-bridge-5.13.24] — 2026-10-07

### Italiano

**Ponte unico: `s3dgraphy.sync` dalla libreria (tappe A1–A3)** — pyarchinit tag `one-bridge-5.13.24-alpha` (solo dev). Commit dev `844ee81f`, `250fac26`, `915387a4`, `319009b7`, `95629db1`, `bb104d34`, `700480ce`.

- **Pin**: `s3dgraphy==1.6.0.dev9` → `1.6.0.dev40`, nuova dipendenza `dtcstamp>=0.1.4` (`requirements.txt`). `ext_libs/` resta un passo d'installazione.
- **20 moduli di `modules/s3dgraphy/sync/` eliminati**: ora vengono dalla libreria; il vecchio percorso d'import (`modules.s3dgraphy.sync.<nome>`) vive in un alias `sys.modules` dentro `__init__.py` fino alla tappa A5. Identici (10): `yed_group_walker`, `yed_detector`, `vocab_types`, `vocab_provider_core`, `uuid7`, `ingest_result`, `group_store`, `conflict_resolver`, `_legacy_paradata_svgs`, `_db_handle`. Deriva riconciliata (7): `yed_rapporti_policy`, `yed_classifier`, `yed_import_pipeline`, `paradata_store`, `edge_registry`, `group_projector`, `yed_table_parser`. Contratto nuovo (3): `pyarchinit_pg_importer` (`apply_legacy_kind`), `rapporti` (grafie canoniche `equals`/`bonded_to`), `_workspace` (il plugin specchia `PYARCHINIT_HOME` in `PYARCHINIT_WORKSPACE_DIR`).
- **`graph_projector.py` riscritto come wrapper** (1489 → ~460 righe): `GraphProjector(_LibGraphProjector)` con passi host `_apply_pyarchinit_attributes`, `_fix_epochs` (fusione doppione epoche), `_build_rapporti_edges`, refine paradata, `_warn_suspicious_chronologies`. `ProjectionError` riesportata dalla libreria.
- **`graph_ingestor.py` resta vendorizzato** con API invariata; nuove adozioni dev40: way-back `unit_code` in `_resolve_unita_tipo` (US masonry → riga USM/WSU), `invalidate_indices` in `_promote_legacy_activitynodegroup`, `ContinuityNode`/`GraphNode` in `_NON_STRAT_TYPES`.
- **`__init__.py`**: vocabolario continuità (`CONTINUITY_LABELS`, `continuity_label`) reinnestato sul modulo `rapporti` della libreria + registrazione in `RAPPORTI_SHORTHAND`.
- Test: `tests/sync` **467 passati, 0 falliti**, 14 xfail (writer GraphML in ritiro ad A4), 10 errori ambientali preesistenti. Nuovi: `test_one_bridge_shim.py`; estesi: `test_usm_kind_dev40.py`, `test_legacy_autopromote.py`.

### English

**One bridge: `s3dgraphy.sync` from the library (stages A1–A3)** — pyarchinit tag `one-bridge-5.13.24-alpha` (dev only).

- **Pin**: `s3dgraphy==1.6.0.dev9` → `1.6.0.dev40`, new dependency `dtcstamp>=0.1.4`. `ext_libs/` stays an install step.
- **20 modules of `modules/s3dgraphy/sync/` deleted**: they now come from the library; the old import path survives via a `sys.modules` alias in `__init__.py` until stage A5 (10 identical, 7 small-drift reconciled, 3 adopted with a new contract: `pyarchinit_pg_importer`, `rapporti` on canonical `equals`/`bonded_to`, `_workspace` with the `PYARCHINIT_HOME` → `PYARCHINIT_WORKSPACE_DIR` mirror).
- **`graph_projector.py` rewritten as a wrapper** (1489 → ~460 lines): `GraphProjector(_LibGraphProjector)` with host passes `_apply_pyarchinit_attributes`, `_fix_epochs` (epoch-twin merge), `_build_rapporti_edges`, paradata refine, `_warn_suspicious_chronologies`.
- **`graph_ingestor.py` stays vendored**, API unchanged; dev40 adoptions: the `unit_code` way-back in `_resolve_unita_tipo` (masonry US → USM/WSU row), `invalidate_indices` in `_promote_legacy_activitynodegroup`, `ContinuityNode`/`GraphNode` in `_NON_STRAT_TYPES`.
- **`__init__.py`**: continuity vocabulary (`CONTINUITY_LABELS`, `continuity_label`) regrafted onto the library's `rapporti` module + registration into `RAPPORTI_SHORTHAND`.
- Tests: `tests/sync` **467 passed, 0 failed**, 14 xfailed (GraphML writer retiring at A4), 10 pre-existing environmental errors. New: `test_one_bridge_shim.py`; extended: `test_usm_kind_dev40.py`, `test_legacy_autopromote.py`.

---

## [vocab-fallback-5.13.23] — 2026-10-07

### Italiano

**Vocabolario delle unità: anche le liste di riserva nominano `USVs` / `USVn`** — pyarchinit tag `vocab-fallback-5.13.23-alpha` (solo dev). Commit dev `b874661c`.

- **`modules/utility/pyarchinit_i18n_stratigraphic.py`**: `_LEGACY_COMMON_ITEMS` passa da `('USVA', 'USVB', 'USVC', 'USD', …)` a `('USVs', 'USVn', 'USD', …)`. È la lista usata da `_build_common_items()` quando `modules.s3dgraphy.sync.vocab_provider.get_default_provider()` non è importabile; l'elenco normale resta quello di `VocabProvider.get_unit_types()` (dalla 5.1.0-alpha), che `get_unit_type_items(lang)` espone alla scheda US.
- **`gui/ui/US_USM.ui`**: le voci di `comboBox_unita_tipo` scritte nella maschera (riserva usata solo se `customize_GUI()` non riesce a ricostruire la combo) diventano `USVs` / `USVn` al posto di `USVA` / `USVB` / `USVC`.
- Nessuna API nuova; nessun cambio di firma. La conversione dei dati resta `scripts/migrations/2026_05_us_vocabulary_alignment.py` (`REPLACEMENTS`: `USVA`→`USVs`, `USVB`→`USVs`, `USVC`→`USVn`) con `plan_changes()` / `apply_changes()` e il wrapper di menu `_run_vocab_alignment_migration()` in `pyarchinitPlugin.py`.
- Test: `tests/sync/test_i18n_compat.py`, `tests/migrations/test_us_vocabulary_alignment.py`, `tests/utility/test_combo_value.py` (17 passati). Suite `tests/utility` + `tests/migrations`: 230 passati, stesso errore preesistente.

### English

**Unit-type vocabulary: the fallback lists name `USVs` / `USVn` too** — pyarchinit tag `vocab-fallback-5.13.23-alpha` (dev only). Dev commit `b874661c`.

- **`modules/utility/pyarchinit_i18n_stratigraphic.py`**: `_LEGACY_COMMON_ITEMS` goes from `('USVA', 'USVB', 'USVC', 'USD', …)` to `('USVs', 'USVn', 'USD', …)`. It is the list `_build_common_items()` falls back to when `modules.s3dgraphy.sync.vocab_provider.get_default_provider()` cannot be imported; the normal list stays the one from `VocabProvider.get_unit_types()` (since 5.1.0-alpha), which `get_unit_type_items(lang)` hands to the US sheet.
- **`gui/ui/US_USM.ui`**: the `comboBox_unita_tipo` items written in the form (the fallback used only if `customize_GUI()` cannot rebuild the combo) become `USVs` / `USVn` instead of `USVA` / `USVB` / `USVC`.
- No new API, no signature change. Converting the data stays `scripts/migrations/2026_05_us_vocabulary_alignment.py` (`REPLACEMENTS`: `USVA`→`USVs`, `USVB`→`USVs`, `USVC`→`USVn`) with `plan_changes()` / `apply_changes()` and the menu wrapper `_run_vocab_alignment_migration()` in `pyarchinitPlugin.py`.
- Tests: `tests/sync/test_i18n_compat.py`, `tests/migrations/test_us_vocabulary_alignment.py`, `tests/utility/test_combo_value.py` (17 passed). Suite `tests/utility` + `tests/migrations`: 230 passed, same pre-existing error.

---

## [db-migrator-5.13.22] — 2026-09-24

### Italiano

**Importazione: tutto il database in un colpo solo, dati e geometrie** — pyarchinit tag `db-migrator-5.13.22-alpha` (solo dev). Commit dev `3c051828`.

- **Nuovo modulo `modules/db/db_migrator.py`** (puro, senza Qt): costanti `ALPHANUMERIC_TABLES` (25), `GEOMETRY_TABLES` (16), `MEDIA_TABLES` (3), `ALL_TABLES` (44), `NOT_MIGRATED` (utenti, ruoli, permessi, log, viste e tabelle di appoggio), `HANDLED_BY_MIGRATOR` (le 12 schede che il vecchio codice non sapeva scrivere), `COMMIT_EVERY`; classe `TableOutcome` (`read`, `written`, `skipped`, `existing`, `error`, `srid_aligned`, `ok`); `copy_table(read_manager, write_manager, name, on_row=None, search_dict=None)`; `migrate(read_manager, write_manager, tables=None, on_table=None, on_row=None, search_dict=None)`; `already_filled(write_manager, tables=None)`; `summary(outcomes)`; `align_geometry_srid(manager, table, srid)`; `geometry_column(mapper)`; interni `_empty_to_null`, `_advance_sequence`, `_sqlite_registration`, `_row_count`, `_mapper_of`, `_short`.
- **`gui/pyarchinitConfigDialog.py`**: nuovi `_import_connection(side)` (stringa di connessione della metà 'rd'/'wt' della tab), `_migration_search_dict()` (filtro campo=valore), `_run_migration(selection)` (avvisi, barra di avanzamento, riepilogo unico); `on_pushButton_import_pressed` manda al motore la voce `ALL` e le schede in `HANDLED_BY_MIGRATOR`.
- **`gui/ui/pyarchinitConfigDialog.ui`**: `comboBox_mapper_read` guadagna 8 voci (INVENTARIO_LAPIDEI, PDF_ADMINISTRATOR, FAUNA, PERSONALE, PRESENZE, ATTREZZATURE, BUDGET, COMPUTO_METRICO) prima di `ALL`, che resta ultima.
- **`modules/db/pyarchinit_db_manager.py`**: `ARCHEOZOOLOGY` aggiunta all'import e ai due dizionari nome→classe (`query_bool`, `group_by`): senza, quella scheda non era leggibile.
- Test: **`tests/migrations/test_db_migrator.py`** (11). Delta suite: `tests/utility` + `tests/migrations` 219 → 230 passati.

### English

**Import: a whole database in one go, data and geometries** — pyarchinit tag `db-migrator-5.13.22-alpha` (dev only). Dev commit `3c051828`.

- **New module `modules/db/db_migrator.py`** (pure, no Qt): constants `ALPHANUMERIC_TABLES` (25), `GEOMETRY_TABLES` (16), `MEDIA_TABLES` (3), `ALL_TABLES` (44), `NOT_MIGRATED` (users, roles, permissions, logs, views and staging tables), `HANDLED_BY_MIGRATOR` (the 12 sheets the old code could not write), `COMMIT_EVERY`; class `TableOutcome` (`read`, `written`, `skipped`, `existing`, `error`, `srid_aligned`, `ok`); `copy_table(read_manager, write_manager, name, on_row=None, search_dict=None)`; `migrate(read_manager, write_manager, tables=None, on_table=None, on_row=None, search_dict=None)`; `already_filled(write_manager, tables=None)`; `summary(outcomes)`; `align_geometry_srid(manager, table, srid)`; `geometry_column(mapper)`; internals `_empty_to_null`, `_advance_sequence`, `_sqlite_registration`, `_row_count`, `_mapper_of`, `_short`.
- **`gui/pyarchinitConfigDialog.py`**: new `_import_connection(side)` (connection string of the 'rd'/'wt' half of the tab), `_migration_search_dict()` (the field=value filter), `_run_migration(selection)` (warnings, progress bar, single summary); `on_pushButton_import_pressed` sends the `ALL` entry and the sheets in `HANDLED_BY_MIGRATOR` to the engine.
- **`gui/ui/pyarchinitConfigDialog.ui`**: `comboBox_mapper_read` gains 8 entries (INVENTARIO_LAPIDEI, PDF_ADMINISTRATOR, FAUNA, PERSONALE, PRESENZE, ATTREZZATURE, BUDGET, COMPUTO_METRICO) before `ALL`, which stays last.
- **`modules/db/pyarchinit_db_manager.py`**: `ARCHEOZOOLOGY` added to the import and to the two name→class dictionaries (`query_bool`, `group_by`): without it that sheet could not be read.
- Tests: **`tests/migrations/test_db_migrator.py`** (11). Suite delta: `tests/utility` + `tests/migrations` 219 → 230 passed.

---

## [periodo-fase-choose-5.13.21] — 2026-09-24

### Italiano

**Scheda US: periodo e fase si scelgono dall'elenco, non si scrivono** — pyarchinit tag `periodo-fase-choose-5.13.21-alpha` (dev) e **`v4.9.17`** (master). Commit dev `ee9e0eb1`, commit master `efbd942f`.

- **Nuovo modulo `modules/utility/combo_value.py`** (puro, duck-typed sul widget; entrambi i rami): `show_value(combo, value)` — sceglie il valore nell'elenco (`findText` + `setCurrentIndex`), lo **aggiunge all'elenco** se non c'è (record con periodi che la Periodizzazione non conosce: rinominati, cancellati, o Periodizzazione mai compilata), lascia la casella vuota per valore vuoto o `None`, e lavora con i segnali della casella zittiti (`blockSignals`). Restituisce `True` quando mostra un valore.
- **`tabs/US_USM.py`** (entrambi i rami): `customize_GUI()` non chiama più `setComboBoxEditable` per `comboBox_per_iniz`, `comboBox_fas_iniz`, `comboBox_per_fin`, `comboBox_fas_fin`; i 20 punti che le riempivano (`fill_fields`, `empty_fields`, `empty_fields_nosite`, `charge_periodo_list`, `charge_periodo_fin_list`, `charge_fase_iniz_list`, `charge_fase_fin_list`) usano `show_value`; `fill_fields()` chiama `self.check_v()` perché i segnali non lo fanno più.
- Perché i segnali sono zittiti: `charge_datazione_list()` è agganciata a `currentIndexChanged` delle caselle e riscrive `lineEdit_datazione` (colonna `datazione`), quindi un record appena aperto sarebbe risultato modificato.
- Test: **`tests/utility/test_combo_value.py`** (7, dev, `QgsApplication` + `QComboBox` reale) — valore dell'elenco, intero, valore fuori elenco conservato, valore vuoto, nessun segnale emesso, più due guardie sul sorgente. Delta suite: `tests/utility` + `tests/migrations` 212 → 219 passati. Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial invariati (il 03 descrive già il vincolo).

### English

**US sheet: period and phase are chosen from the list, not typed** — pyarchinit tags `periodo-fase-choose-5.13.21-alpha` (dev) and **`v4.9.17`** (master). Dev commit `ee9e0eb1`, master commit `efbd942f`.

- **New module `modules/utility/combo_value.py`** (pure, duck-typed on the widget; both branches): `show_value(combo, value)` — selects the value in the list (`findText` + `setCurrentIndex`), **adds it to the list** when it is not there (records holding periods Periodizzazione does not know: renamed, removed, or a Periodizzazione never filled in), leaves the box empty for an empty value or `None`, and works with the signals of the box silenced (`blockSignals`). Returns `True` when a value is shown.
- **`tabs/US_USM.py`** (both branches): `customize_GUI()` no longer calls `setComboBoxEditable` for `comboBox_per_iniz`, `comboBox_fas_iniz`, `comboBox_per_fin`, `comboBox_fas_fin`; the 20 places that filled them (`fill_fields`, `empty_fields`, `empty_fields_nosite`, `charge_periodo_list`, `charge_periodo_fin_list`, `charge_fase_iniz_list`, `charge_fase_fin_list`) use `show_value`; `fill_fields()` calls `self.check_v()` since the signals no longer do.
- Why the signals are silenced: `charge_datazione_list()` is connected to `currentIndexChanged` of those boxes and rewrites `lineEdit_datazione` (the `datazione` column), so a record just opened would have looked modified.
- Tests: **`tests/utility/test_combo_value.py`** (7, dev, real `QgsApplication` + `QComboBox`) — a value of the list, an integer, a value outside the list kept, an empty value, no signal emitted, plus two source guards. Suite delta: `tests/utility` + `tests/migrations` 212 → 219 passed. Docs: bilingual `dev_logs/CHANGELOG.md`; tutorials unchanged (03 already states the constraint).

---

## [record-compare-5.13.20] — 2026-09-24

### Italiano

**Schede: le modifiche a un record esistente si salvano di nuovo, e un record che nessuno ha toccato non risulta più modificato** — pyarchinit tag `record-compare-5.13.20-alpha` (dev) e **`v4.9.16`** (master). Commit dev `611fa30c`, commit master `802ec402` (preceduto da `67ef6b95`, scheda US).

- **Nuovo modulo `modules/utility/record_compare.py`** (puro, niente Qt né database; presente su entrambi i rami): `same_value(v)` — `''` per `None` e per la stringa `'None'`, altrimenti `str(v)` — e `records_equal(corr, temp)`, che confronta le due liste valore per valore e ricade sul confronto diretto quando non sono liste (alcune schede vi parcheggiano l'intero record ORM).
- **`tabs/*.py`**: `records_equal_check()` usa `records_equal(self.DATA_LIST_REC_CORR, self.DATA_LIST_REC_TEMP)` in tutte le schede che tengono le due liste — 21 su dev, 18 su master.
- **Solo master (residui Python 2):** `set_LIST_REC_CORR()` legge il record con `str(getattr(self.DATA_LIST[self.REC_CORR], i))` invece di `eval("unicode(...)")` in 13 schede (US_USM, Site, Inv_Materiali, Tomba, Struttura, Tafonomia, Campioni, Documentazione, Periodizzazione, Thesaurus, Schedaind, Inv_Lapidei, Pdf_administrator): il `NameError` veniva catturato e ogni modifica risultava «nessuna modifica», quindi l'UPDATE non partiva mai. Inoltre `gui/ui/US_USM.ui` rende editabile `comboBox_unita_tipo` (altrimenti `setEditText()` non fa nulla e la voce «Unità tipo» non mostra il valore del record), `tabs/Site.py` usa `str()` nelle 6 chiamate del geocoding e `tabs/Pdf_administrator.py` perde il `from pyarchinit_conn_strings import *` interno a `connect()`, che era un `SyntaxError` e impediva l'import della scheda.
- Test: **`tests/utility/test_record_compare.py`** (7 test, dev) — valori equivalenti, modifica reale riconosciuta, lunghezze diverse, oggetti non-lista, più due guardie sul sorgente (nessuna scheda confronta le liste da sé, nessuna legge un record con `eval("unicode(...)")`). Delta suite: `tests/utility` + `tests/migrations` 205 → 212 passati, stesso errore preesistente. Docs: `dev_logs/CHANGELOG.md` bilingue.

### English

**Sheets: changes to an existing record are saved again, and a record nobody touched is no longer reported as modified** — pyarchinit tags `record-compare-5.13.20-alpha` (dev) and **`v4.9.16`** (master). Dev commit `611fa30c`, master commit `802ec402` (preceded by `67ef6b95`, US sheet).

- **New module `modules/utility/record_compare.py`** (pure, no Qt, no database; on both branches): `same_value(v)` — `''` for `None` and for the string `'None'`, else `str(v)` — and `records_equal(corr, temp)`, which compares the two lists value by value and falls back to a plain comparison when they are not lists (some sheets park the whole ORM record there).
- **`tabs/*.py`**: `records_equal_check()` uses `records_equal(self.DATA_LIST_REC_CORR, self.DATA_LIST_REC_TEMP)` in every sheet that keeps the two lists — 21 on dev, 18 on master.
- **Master only (Python 2 leftovers):** `set_LIST_REC_CORR()` reads the record with `str(getattr(self.DATA_LIST[self.REC_CORR], i))` instead of `eval("unicode(...)")` in 13 sheets (US_USM, Site, Inv_Materiali, Tomba, Struttura, Tafonomia, Campioni, Documentazione, Periodizzazione, Thesaurus, Schedaind, Inv_Lapidei, Pdf_administrator): the `NameError` was caught and every change was reported as "no changes", so the UPDATE never ran. Also `gui/ui/US_USM.ui` makes `comboBox_unita_tipo` editable (otherwise `setEditText()` does nothing and "Unità tipo" never shows the value held in the record), `tabs/Site.py` uses `str()` in the 6 geocoding calls, and `tabs/Pdf_administrator.py` drops the `from pyarchinit_conn_strings import *` inside `connect()`, a `SyntaxError` that kept the sheet from being imported at all.
- Tests: **`tests/utility/test_record_compare.py`** (7 tests, dev) — equivalent values, a real change recognised, different lengths, non-list objects, plus two source guards (no sheet compares the lists by itself, none reads a record with `eval("unicode(...)")`). Suite delta: `tests/utility` + `tests/migrations` 205 → 212 passed, same pre-existing error. Docs: bilingual `dev_logs/CHANGELOG.md`.

---

## [us-style-order-5.13.19] — 2026-09-11

### Italiano

**GIS US: stile esistente come modello, categoria `cont_per`, ordine di disegno come il Time Manager** — pyarchinit tag `us-style-order-5.13.19-alpha` (solo dev). Commit dev `311c07ff`.

- **Nuovo modulo `modules/utility/stratigraphic_order.py`** (puro): costante `PERIOD_FIELDS`; `norm(value)` (periodo/fase/cont_per confrontabili: `'2'`, `2`, `2.0` → `'2'`); `period_starts(rows)` (anni di inizio per fase, periodo e codice `cont_per`, per sito, da righe `(sito, periodo, fase, cron_iniziale, cont_per)`); `period_start(starts, sito, periodo, fase, cont_per)`; `period_case(combos)` (espressione QGIS `CASE WHEN … THEN anno END` sui valori esatti del layer); `order_clauses(field_names, period_expression=None)` → `(espressione, ascendente, nulli prima)`.
- **`modules/utility/create_style.py`**: nuove funzioni di modulo `apply_stratigraphic_order(layer, periodization=None, override=True)` (ordine sul renderer), `_template_symbols(renderer)`, `_template_symbol(renderer)`, `_shipped_us_styles()`, `_value_colour(value)`; `FIELD_LABELS['cont_per']`, `STYLE_SOURCE_LABELS`. `USViewStyler`: `periodization`, `_load_periodization()`, `choose_existing_style(layer)`, `_load_template(layer, template)`, `apply_style_to_layer(layer, choice=None)` (scelta chiesta una volta per styler), `_category_label(field, value)`, `_apply_temp_style(layer, category_field, template=None)`.
- **`modules/gis/pyarchinit_pyqgis.py`**: `_apply_us_feature_ordering` usa `apply_stratigraphic_order(layer, override=False)`; `charge_vector_layers_all_period` passa `choice` allo styler e riapplica l'ordine dopo aver ricostruito le regole.
- Test: `tests/utility/test_stratigraphic_order.py`, `tests/utility/test_us_styler.py`, `tests/utility/test_us_style_choice_respected.py`. Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial 14 e 25.

### English

**GIS US: existing style as template, `cont_per` category, drawing order like the Time Manager** — pyarchinit tag `us-style-order-5.13.19-alpha` (dev only). Dev commit `311c07ff`.

- **New module `modules/utility/stratigraphic_order.py`** (pure): constant `PERIOD_FIELDS`; `norm(value)` (comparable periodo/fase/cont_per: `'2'`, `2`, `2.0` → `'2'`); `period_starts(rows)` (start years per phase, period and `cont_per` code, per site, from `(sito, periodo, fase, cron_iniziale, cont_per)` rows); `period_start(starts, sito, periodo, fase, cont_per)`; `period_case(combos)` (QGIS expression `CASE WHEN … THEN year END` on the exact values of the layer); `order_clauses(field_names, period_expression=None)` → `(expression, ascending, nulls first)`.
- **`modules/utility/create_style.py`**: new module functions `apply_stratigraphic_order(layer, periodization=None, override=True)` (order on the renderer), `_template_symbols(renderer)`, `_template_symbol(renderer)`, `_shipped_us_styles()`, `_value_colour(value)`; `FIELD_LABELS['cont_per']`, `STYLE_SOURCE_LABELS`. `USViewStyler`: `periodization`, `_load_periodization()`, `choose_existing_style(layer)`, `_load_template(layer, template)`, `apply_style_to_layer(layer, choice=None)` (choice asked once per styler), `_category_label(field, value)`, `_apply_temp_style(layer, category_field, template=None)`.
- **`modules/gis/pyarchinit_pyqgis.py`**: `_apply_us_feature_ordering` uses `apply_stratigraphic_order(layer, override=False)`; `charge_vector_layers_all_period` passes `choice` to the styler and sets the order again after rebuilding the rules.
- Tests: `tests/utility/test_stratigraphic_order.py`, `tests/utility/test_us_styler.py`, `tests/utility/test_us_style_choice_respected.py`. Docs: bilingual `dev_logs/CHANGELOG.md`; tutorials 14 and 25.

---

## [us-style-choice-5.13.18] — 2026-09-11

### Italiano

**GIS SQLite: i layer US/USM mantengono lo stile scelto dall'utente** — pyarchinit tag `us-style-choice-5.13.18-alpha` (solo dev). Commit dev `5f68cc2b`.

- **`modules/gis/pyarchinit_pyqgis.py`**: `Pyarchinit_pyqgis.charge_vector_layers` (ramo SQLite) non chiama più `create_us_nested_symbology()` dopo `USViewStyler.apply_style_to_layer()`, che ne sostituiva il renderer; `Pyarchinit_pyqgis.charge_usm_layers` (ramo SQLite) usa ora `USViewStyler(Connection(), sito=...)` + `apply_style_to_layer()` + `_apply_us_feature_ordering()`, come il ramo PostgreSQL. `create_us_nested_symbology()` resta nei caricamenti senza scelta di stile.
- Test: `tests/utility/test_us_style_choice_respected.py`. Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial GIS.

### English

**GIS SQLite: US/USM layers keep the style chosen by the user** — pyarchinit tag `us-style-choice-5.13.18-alpha` (dev only). Dev commit `5f68cc2b`.

- **`modules/gis/pyarchinit_pyqgis.py`**: `Pyarchinit_pyqgis.charge_vector_layers` (SQLite branch) no longer calls `create_us_nested_symbology()` after `USViewStyler.apply_style_to_layer()`, which replaced its renderer; `Pyarchinit_pyqgis.charge_usm_layers` (SQLite branch) now uses `USViewStyler(Connection(), sito=...)` + `apply_style_to_layer()` + `_apply_us_feature_ordering()`, like the PostgreSQL branch. `create_us_nested_symbology()` stays in the loaders with no style choice.
- Tests: `tests/utility/test_us_style_choice_respected.py`. Docs: bilingual `dev_logs/CHANGELOG.md`; GIS tutorial.

---

## [qgis4-python-env-5.13.17] — 2026-09-11

### Italiano

**QGIS 4: pacchetti installati per il Python che esegue QGIS (`No module named 'psycopg2._psycopg'`)** — pyarchinit tag `qgis4-python-env-5.13.17-alpha` (solo dev). Commit dev `02f2dda9`.

- **Nuovo modulo `modules/utility/python_env.py`** (solo libreria standard, importato in cima a `__init__.py`): costante `MARKER` (`.pyarchinit_python`); `python_tag(version=None)`, `abi_tag(version=None, machine=None)` (es. `cp312-arm64`); `read_marker(ext_dir)`, `write_marker(ext_dir, tag=None)`; `foreign_extension(ext_dir, version=None)` (primo modulo compilato `.so`/`.pyd` con tag `cpython-XY`/`cpXY` di un altro Python; `abi3` ignorati); `ensure_ext_libs(plugin_dir, version=None, machine=None, log=print)` (sposta un `ext_libs` di un altro Python in `ext_libs_<tag>`, rimette al suo posto quello giusto se esiste, scrive il marker; non solleva eccezioni); `candidates(system=None, executable=None, prefix=None, base_prefix=None, version=None)` (interpreti da provare, con `PYTHONHOME`, quelli della QGIS in esecuzione per primi; mai il binario QGIS); `probe(python, home=None, timeout=20)` → `(major, minor, machine, has_pip)`; `pip_interpreter(extra=(), version=None, machine=None)` → `(python, env)` o `None`; `reset_cache()`.
- **`__init__.py`**: `_EXT_LIBS_DIR = ensure_ext_libs(...)`; `PackageManager.REQUIREMENT_ALIASES` (`psycopg2-binary` → `psycopg2`); nuovi `PackageManager._python_fallbacks()`, `_pip_install(args, timeout=900)`, `_reinstall_pillow_in_qgis(package)`; `install(package)` unificato per tutti i sistemi; `check_required_packages` usa l'`ext_libs` attivo.
- Test: `tests/utility/test_python_env.py`. Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial 01 in 10 lingue.

### English

**QGIS 4: packages installed for the Python running QGIS (`No module named 'psycopg2._psycopg'`)** — pyarchinit tag `qgis4-python-env-5.13.17-alpha` (dev only). Dev commit `02f2dda9`.

- **New module `modules/utility/python_env.py`** (standard library only, imported at the top of `__init__.py`): constant `MARKER` (`.pyarchinit_python`); `python_tag(version=None)`, `abi_tag(version=None, machine=None)` (e.g. `cp312-arm64`); `read_marker(ext_dir)`, `write_marker(ext_dir, tag=None)`; `foreign_extension(ext_dir, version=None)` (first compiled `.so`/`.pyd` module tagged `cpython-XY`/`cpXY` for another Python; `abi3` ignored); `ensure_ext_libs(plugin_dir, version=None, machine=None, log=print)` (moves an `ext_libs` of another Python to `ext_libs_<tag>`, puts back the matching one when present, writes the marker; never raises); `candidates(system=None, executable=None, prefix=None, base_prefix=None, version=None)` (interpreters to try, with `PYTHONHOME`, those of the running QGIS first; never the QGIS binary); `probe(python, home=None, timeout=20)` → `(major, minor, machine, has_pip)`; `pip_interpreter(extra=(), version=None, machine=None)` → `(python, env)` or `None`; `reset_cache()`.
- **`__init__.py`**: `_EXT_LIBS_DIR = ensure_ext_libs(...)`; `PackageManager.REQUIREMENT_ALIASES` (`psycopg2-binary` → `psycopg2`); new `PackageManager._python_fallbacks()`, `_pip_install(args, timeout=900)`, `_reinstall_pillow_in_qgis(package)`; `install(package)` unified for every system; `check_required_packages` uses the active `ext_libs`.
- Tests: `tests/utility/test_python_env.py`. Docs: bilingual `dev_logs/CHANGELOG.md`; tutorial 01 in 10 languages.

---

## [spatial-views-startup-5.13.16] — 2026-09-11

### Italiano

**Viste spaziali SQLite di nuovo disegnate + primo avvio con finestre in primo piano** — pyarchinit tag `spatial-views-startup-5.13.16-alpha` (dev) e `v4.9.15` (master, solo la parte viste). Commit dev `d0c8b9de` (viste), `8a155dab` (primo avvio); master `8afbcc98`.

- **Nuovo modulo `modules/db/spatial_view_repair.py`** (solo `sqlite3`, identico su dev e master): dataclass `ViewStatus(view, geometry, key, base, base_geometry, state, base_indexed, fix_sql, detail)` con stati `ok`/`bad_key`/`stale`/`missing`/`broken`/`unsafe`/`unregistered`; `rewrite_view_with_base_rowid(sql, base_table, key='rowid')` (sostituisce o inserisce `<base>.ROWID AS rowid`; `None` per `DISTINCT`/`GROUP BY`/`UNION` o tabella di base assente dal `FROM`); `audit_spatial_views(con, canonical=None)` (non scrive nulla; ogni correzione provata prima su una vista `TEMP`); `has_work(statuses)`; `repair_spatial_views(con, statuses=None, canonical=None)` (una `SAVEPOINT` per correzione; `CreateSpatialIndex` sulle tabelle di base senza indice).
- **Nuovo modulo `modules/db/spatial_view_definitions.py`**: `CANONICAL_VIEWS`, le 13 viste standard del DB di esempio di master.
- **`modules/db/spatial_index_repair.py`**: nuova `ensure_spatial_layers(db_path, load_spatialite, force=False, backup=True, log=None, canonical_views=None)` (indici **e** viste; `ensure_spatial_indexes` resta come alias); `audit_spatial_indexes` include ora anche le colonne con `spatial_index_enabled = 0`.
- **Solo dev:** `pyarchinit_db_manager.connection()` chiama `ensure_spatial_layers`; nuovo `_register_ut_views()`; 17 `CREATE VIEW` SQLite con il ROWID della tabella di base; `_recreate_sqlite_views` salta le viste su tabelle inesistenti; rinomina di `tomba_table` con `legacy_alter_table=ON`. **Dev e master:** viste quote del pulsante "aggiorna SQLite" di `gui/pyarchinitConfigDialog.py`; template e DB di esempio riparati.
- **Nuovo modulo `modules/utility/startup_ui.py`** (solo dev): `italian()`, `bring_to_front(widget)`, `exec_on_top(box, splash=None)`, `ask_yes_no(title, text, splash=None, default_yes=True)`, `no_console_window()`. **`gui/pyarchinit_splash.py`**: `set_progress(value, caption='')` su `FuturisticSplashWidget` e `PyArchInitSplash`. **`__init__.py`**: domanda di migrazione, avviso font e finestra di installazione in primo piano; `Worker` segnala l'avanzamento prima e dopo ogni pacchetto.
- Test: `tests/migrations/test_spatial_view_repair.py`, `tests/migrations/test_spatial_view_sql_sources.py`, `tests/migrations/test_spatial_index_repair.py`, `tests/utility/test_shipped_sqlite_spatial_index.py`, `tests/utility/test_startup_ui.py`. Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial 01 e 14 in 10 lingue.

### English

**SQLite spatial views drawn again + first start with windows in front** — pyarchinit tag `spatial-views-startup-5.13.16-alpha` (dev) and `v4.9.15` (master, views part only). Dev commits `d0c8b9de` (views), `8a155dab` (first start); master `8afbcc98`.

- **New module `modules/db/spatial_view_repair.py`** (`sqlite3` only, identical on dev and master): dataclass `ViewStatus(view, geometry, key, base, base_geometry, state, base_indexed, fix_sql, detail)` with states `ok`/`bad_key`/`stale`/`missing`/`broken`/`unsafe`/`unregistered`; `rewrite_view_with_base_rowid(sql, base_table, key='rowid')` (replaces or inserts `<base>.ROWID AS rowid`; `None` for `DISTINCT`/`GROUP BY`/`UNION` or a base table missing from `FROM`); `audit_spatial_views(con, canonical=None)` (writes nothing; every fix is first proven on a `TEMP` view); `has_work(statuses)`; `repair_spatial_views(con, statuses=None, canonical=None)` (one `SAVEPOINT` per fix; `CreateSpatialIndex` on unindexed base tables).
- **New module `modules/db/spatial_view_definitions.py`**: `CANONICAL_VIEWS`, the 13 standard views of master's sample DB.
- **`modules/db/spatial_index_repair.py`**: new `ensure_spatial_layers(db_path, load_spatialite, force=False, backup=True, log=None, canonical_views=None)` (indexes **and** views; `ensure_spatial_indexes` kept as an alias); `audit_spatial_indexes` now also covers columns with `spatial_index_enabled = 0`.
- **Dev only:** `pyarchinit_db_manager.connection()` calls `ensure_spatial_layers`; new `_register_ut_views()`; 17 SQLite `CREATE VIEW` statements with the base table's ROWID; `_recreate_sqlite_views` skips views on missing tables; `tomba_table` rename with `legacy_alter_table=ON`. **Dev and master:** quote views of the "update SQLite" button in `gui/pyarchinitConfigDialog.py`; template and sample DB repaired.
- **New module `modules/utility/startup_ui.py`** (dev only): `italian()`, `bring_to_front(widget)`, `exec_on_top(box, splash=None)`, `ask_yes_no(title, text, splash=None, default_yes=True)`, `no_console_window()`. **`gui/pyarchinit_splash.py`**: `set_progress(value, caption='')` on `FuturisticSplashWidget` and `PyArchInitSplash`. **`__init__.py`**: migration question, font warning and install dialog in front; `Worker` reports progress before and after each package.
- Tests: `tests/migrations/test_spatial_view_repair.py`, `tests/migrations/test_spatial_view_sql_sources.py`, `tests/migrations/test_spatial_index_repair.py`, `tests/utility/test_shipped_sqlite_spatial_index.py`, `tests/utility/test_startup_ui.py`. Docs: bilingual `dev_logs/CHANGELOG.md`; tutorials 01 and 14 in 10 languages.

---

## [spatial-index-repair-5.13.15] — 2026-09-10

### Italiano

**Indici spaziali SpatiaLite: template dei nuovi DB corretto + riparazione automatica alla connessione** — pyarchinit tag `spatial-index-repair-5.13.15-alpha` (dev) e `v4.9.14` (master). Commit dev `5d61d2f3` (template) e `5cd15c5e` (riparazione automatica); master `884c0364` e `779b7a15`.

- **Nuovo modulo `modules/db/spatial_index_repair.py`** (solo `sqlite3` della libreria standard, identico su dev e master): costante `IGNORED_TABLES` (`iso_metadata`); dataclass `IndexStatus(table, column, geometries, indexed, triggers)` con proprietà `ok` (3 trigger `gii_/giu_/gid_` e righe R*Tree = geometrie non nulle); `audit_spatial_indexes(con)` (non richiede SpatiaLite); `repair_spatial_indexes(con, statuses=None)` (una SAVEPOINT per colonna: `DisableSpatialIndex`, drop della tabella `idx_` orfana, `CreateSpatialIndex`, `RecoverSpatialIndex` se serve, `UpdateLayerStatistics`); `ensure_spatial_indexes(db_path, load_spatialite, force=False, backup=True, log=None)` (una volta per sessione per file, backup `<db>.pre_spatial_index_repair_<UTC>` con l'API di backup di sqlite3, non solleva mai eccezioni); `reset_session_cache()`.
- **`modules/db/pyarchinit_db_manager.py`**: `connection()` chiama `ensure_spatial_indexes(db_path, lambda c: self.load_spatialite(c, None))` per i DB SQLite — su dev dopo `check_and_update_sqlite_db`, su master dopo `DB_update(...).update_table()`.
- **`resources/dbfiles/pyarchinit.sqlite` e `pyarchinit_db.sqlite`**: indici spaziali ricostruiti (dev: `pyunitastratigrafiche`, `pyunitastratigrafiche_usm`, `pyarchinit_us_negative_doc`; master: `pyarchinit_us_negative_doc`). **`scripts/fixes/final_postgres_alignment.py`** (solo dev): ricostruisce sempre l'indice dopo aver ricreato le tabelle.
- Test: `tests/migrations/test_spatial_index_repair.py` (9), `tests/utility/test_shipped_sqlite_spatial_index.py` (2). Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial 14 in 10 lingue.

### English

**SpatiaLite spatial indexes: template for new DBs fixed + automatic repair on connection** — pyarchinit tag `spatial-index-repair-5.13.15-alpha` (dev) and `v4.9.14` (master). Dev commits `5d61d2f3` (template) and `5cd15c5e` (automatic repair); master `884c0364` and `779b7a15`.

- **New module `modules/db/spatial_index_repair.py`** (standard-library `sqlite3` only, identical on dev and master): constant `IGNORED_TABLES` (`iso_metadata`); dataclass `IndexStatus(table, column, geometries, indexed, triggers)` with an `ok` property (3 `gii_/giu_/gid_` triggers and R*Tree rows = non-null geometries); `audit_spatial_indexes(con)` (no SpatiaLite needed); `repair_spatial_indexes(con, statuses=None)` (one SAVEPOINT per column: `DisableSpatialIndex`, drop of the orphan `idx_` table, `CreateSpatialIndex`, `RecoverSpatialIndex` when needed, `UpdateLayerStatistics`); `ensure_spatial_indexes(db_path, load_spatialite, force=False, backup=True, log=None)` (once per session per file, backup `<db>.pre_spatial_index_repair_<UTC>` through the sqlite3 backup API, never raises); `reset_session_cache()`.
- **`modules/db/pyarchinit_db_manager.py`**: `connection()` calls `ensure_spatial_indexes(db_path, lambda c: self.load_spatialite(c, None))` for SQLite DBs — on dev after `check_and_update_sqlite_db`, on master after `DB_update(...).update_table()`.
- **`resources/dbfiles/pyarchinit.sqlite` and `pyarchinit_db.sqlite`**: spatial indexes rebuilt (dev: `pyunitastratigrafiche`, `pyunitastratigrafiche_usm`, `pyarchinit_us_negative_doc`; master: `pyarchinit_us_negative_doc`). **`scripts/fixes/final_postgres_alignment.py`** (dev only): always rebuilds the index after recreating the tables.
- Tests: `tests/migrations/test_spatial_index_repair.py` (9), `tests/utility/test_shipped_sqlite_spatial_index.py` (2). Docs: bilingual `dev_logs/CHANGELOG.md`; tutorial 14 in 10 languages.

---

## [periodization-check-5.13.14] — 2026-08-27

### Italiano

**Periodizzazione: avviso in export per cronologie con inizio > fine (anni a.C. senza segno)** — pyarchinit tag `periodization-check-5.13.14-alpha` (dev) e `v4.9.13` (master, solo la parte DOT).

- **Nuovo modulo `modules/utility/periodization_checks.py`** (puro): dataclass `SuspiciousChronology(periodo, fase, cron_iniziale, cron_finale, label)`, `suspicious_chronologies(rows)` (tuple `(periodo, fase, cron_iniziale, cron_finale[, label])`, anni coerciti a int, None/non numerici saltati), `format_chronology_warning(bad, lang='it')` (it/en/de, fallback en).
- **`modules/s3dgraphy/sync/graph_projector.py`** (`_enrich_into`): aggiunge l'avviso a `graph.warnings`; **`modules/s3dgraphy/sync/graphml_writer.py`** (`_filter_by_site`): i `warnings` del grafo non filtrato vengono riportati sul grafo filtrato → `ExportResult.warnings`.
- **`tabs/Interactive_matrix.py`** (`generate_matrix`, `generate_matrix_3`): `QMessageBox.warning` con l'elenco dei periodi prima dell'export con periodizzazione.
- Test: `tests/utility/test_periodization_checks.py` (3), `tests/sync/test_export_chronology_warning.py` (2). Tutorial 04/11/36 in 10 lingue.

### English

**Periodization: export warning for chronologies with start > end (BC years without sign)** — pyarchinit tag `periodization-check-5.13.14-alpha` (dev) and `v4.9.13` (master, DOT part only).

- **New module `modules/utility/periodization_checks.py`** (pure): dataclass `SuspiciousChronology(periodo, fase, cron_iniziale, cron_finale, label)`, `suspicious_chronologies(rows)` (`(periodo, fase, cron_iniziale, cron_finale[, label])` tuples, years coerced to int, None/non-numeric skipped), `format_chronology_warning(bad, lang='it')` (it/en/de, en fallback).
- **`modules/s3dgraphy/sync/graph_projector.py`** (`_enrich_into`): appends the warning to `graph.warnings`; **`modules/s3dgraphy/sync/graphml_writer.py`** (`_filter_by_site`): warnings of the unfiltered graph are carried onto the filtered graph → `ExportResult.warnings`.
- **`tabs/Interactive_matrix.py`** (`generate_matrix`, `generate_matrix_3`): `QMessageBox.warning` listing the periods before the period export.
- Tests: `tests/utility/test_periodization_checks.py` (3), `tests/sync/test_export_chronology_warning.py` (2). Tutorials 04/11/36 in 10 languages.

---

## [matrix-poster-5.13.13] — 2026-08-27

### Italiano

**Harris matrix: export con periodizzazione, PDF/SVG entro 200 pollici, poster multi-pagina; GraphML righe epoca da `datazione_estesa`** — pyarchinit tag `matrix-poster-5.13.13-alpha` (dev) e `v4.9.12` (master, solo la parte matrix).

- **`modules/utility/matrix_layout_policy.py`**: `graphviz_stderr_guard(label)` (context manager: redirige `sys.stderr` in un buffer attorno a `render()`/`pipe()` e lo ristampa con `print()`; risolve `'NoneType' object has no attribute 'write'` quando `sys.stderr` è `None`), `MIN_RASTER_DPI` 12 → 1, `_BB_RE` accetta la notazione esponenziale, nuovi `MAX_VECTOR_PT = 14400`, `VECTOR_SIZE_INCHES = 199`, `_set_root_attr()`, `vector_dot_source(dot_text)` (dpi=72 + cap `size` sopra 14 400 pt).
- **Nuovo modulo `modules/utility/matrix_poster.py`** (puro, PyMuPDF importato lazy): `PAPER_PT`, `POSTER_SCALE_MODES`, `OVERLAP_PT = 57`, `MARGIN_PT = 20`, dataclass `Tile` / `PosterPlan` (`pages`, `describe()`), `plan_poster(content_w, content_h, paper='A0', mode='fit_height', landscape=None)`, `build_poster_pdf(src_pdf, out_pdf, plan, label=True)`.
- **`modules/utility/pyarchinit_matrix_exp.py`**: `_render(graph, **kw)` e `_pipe(source_text, fmt)` (render protetti), `_poster_settings(dialog)`, `_render_matrix_poster(dot_path, paper, mode)` → `(path, plan)`, `_large_matrix_notice(dpi, poster=None)`, `_poster_notice(poster)`; cluster contemporanei `f'{fase_key}_cont'`; subgraph `main1`/`main2` fuori dai loop.
- **`gui/ui/Setting_Matrix.ui`**: `checkBox_poster`, `comboBox_poster_paper` (A0..A3), `comboBox_poster_scale` (indice → `POSTER_SCALE_MODES`).
- **`modules/s3dgraphy/sync/graph_projector.py`** (solo dev): `EpochNode(name=datazione_estesa or descrizione or "Period P Phase F", description=descrizione)`, `attributes['datazione_estesa']` reale, suffisso `" (periodo P, fase F)"` per nomi duplicati (`Counter`), fallback alla query a 5 colonne.
- Test: `tests/utility/test_matrix_poster.py` (5), `test_matrix_layout_policy.py` (8), `tests/sync/test_graph_projector.py` (9). Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial 11 e 36 in 10 lingue.

### English

**Harris matrix: period export, PDF/SVG within 200 inches, multi-page poster; GraphML epoch rows from `datazione_estesa`** — pyarchinit tag `matrix-poster-5.13.13-alpha` (dev) and `v4.9.12` (master, matrix part only).

- **`modules/utility/matrix_layout_policy.py`**: `graphviz_stderr_guard(label)` (context manager: redirects `sys.stderr` into a buffer around `render()`/`pipe()` and re-emits it with `print()`; fixes `'NoneType' object has no attribute 'write'` when `sys.stderr` is `None`), `MIN_RASTER_DPI` 12 → 1, `_BB_RE` accepts exponent notation, new `MAX_VECTOR_PT = 14400`, `VECTOR_SIZE_INCHES = 199`, `_set_root_attr()`, `vector_dot_source(dot_text)` (dpi=72 + `size` cap above 14 400 pt).
- **New module `modules/utility/matrix_poster.py`** (pure, PyMuPDF imported lazily): `PAPER_PT`, `POSTER_SCALE_MODES`, `OVERLAP_PT = 57`, `MARGIN_PT = 20`, dataclasses `Tile` / `PosterPlan` (`pages`, `describe()`), `plan_poster(content_w, content_h, paper='A0', mode='fit_height', landscape=None)`, `build_poster_pdf(src_pdf, out_pdf, plan, label=True)`.
- **`modules/utility/pyarchinit_matrix_exp.py`**: `_render(graph, **kw)` and `_pipe(source_text, fmt)` (guarded renders), `_poster_settings(dialog)`, `_render_matrix_poster(dot_path, paper, mode)` → `(path, plan)`, `_large_matrix_notice(dpi, poster=None)`, `_poster_notice(poster)`; contemporary cluster `f'{fase_key}_cont'`; `main1`/`main2` subgraphs hoisted out of the loops.
- **`gui/ui/Setting_Matrix.ui`**: `checkBox_poster`, `comboBox_poster_paper` (A0..A3), `comboBox_poster_scale` (index → `POSTER_SCALE_MODES`).
- **`modules/s3dgraphy/sync/graph_projector.py`** (dev only): `EpochNode(name=datazione_estesa or descrizione or "Period P Phase F", description=descrizione)`, real `attributes['datazione_estesa']`, `" (periodo P, fase F)"` suffix for duplicate names (`Counter`), fallback to the 5-column query.
- Tests: `tests/utility/test_matrix_poster.py` (5), `test_matrix_layout_policy.py` (8), `tests/sync/test_graph_projector.py` (9). Docs: bilingual `dev_logs/CHANGELOG.md`; tutorials 11 and 36 in 10 languages.

---

## [large-relations-5.13.12] — 2026-08-27

### Italiano

**Fix per DB grandi: lock nel backfill node_uuid, scheda US PDF con centinaia di rapporti, Harris matrix oltre 600 archi** — pyarchinit tag `large-relations-5.13.12-alpha` (ramo `Stratigraph_00001`, commit `8ef4347c`); i fix PDF e matrix sono usciti anche su `master` come **4.9.11** (tag `v4.9.11`, commit `26adb90b`). Tutto emerso su un DB SQLite da 11 MB con 1311 US e due hub con ~545 rapporti ciascuno.

- **`scripts/migrations/_2026_05_node_uuid_backfill_lib.py`**: `backfill_uuids()` faceva la reflection delle PK con `inspect(handle.engine)` (seconda connessione del pool) dentro `engine.begin()`; superata la page-cache SQLite il writer saliva a lock EXCLUSIVE e la reflection attendeva la stessa transazione → `OperationalError: database is locked`. Ora `inspect(conn)` sulla connessione della transazione; `add_columns()` chiama `_columns_of()` prima di aprire la transazione. Test `tests/migrations/test_node_uuid_backfill.py::test_backfill_survives_page_cache_spill` (`PRAGMA cache_size=1`).
- **`modules/utility/pyarchinit_exp_USsheet_pdf.py`**: nuove costanti `MAX_INLINE_RAPPORTI = 80`, `MAX_INLINE_RAPPORTI_INDEX = 40`, `ANNEX_TARGETS_PER_ROW = 60`, dizionario `_RAPPORTI_I18N` (it/en/de/fr/es); helper `_cap_rapporti(obj, limit, more_fmt)`; metodi `single_US_pdf_sheet.cap_rapporti_for_sheet(lang)` (chiamato dopo `unzip_rapporti_stratigrafici*()` in `create_sheet_archeo3_usm_fields_2` / `create_sheet_en` / `create_sheet_de`) e `single_US_pdf_sheet.create_rapporti_annex(lang) -> list[Flowable]` (allegato con una riga ogni 60 US, `[]` se nulla è stato troncato); tutti i `build_US_sheets*` accodano l'allegato dopo la scheda; `US_index_pdf_sheet.getTable*` limitano a 40. Risolve `reportlab.platypus.doctemplate.LayoutError: Flowable ... too large on page` (blocco righe 13-22 bloccato dagli SPAN; `Table(splitInRow=1)` scartato: una riga per pagina). Test `tests/utility/test_us_pdf_rapporti_overflow.py` (11).
- **Nuovo modulo `modules/utility/matrix_layout_policy.py`** (puro, senza Qt): `LARGE_MATRIX_EDGES = 600`, `LARGE_GRAPH_ATTRS`, `is_large_matrix(n_edges)`, `apply_large_graph_policy(graph_attr, n_edges)` (`splines=ortho → polyline`, `nodesep=0.3`, `ranksep=1`), `laid_out_size_points(dot_text)`, `safe_raster_dpi(dot_text, requested_dpi, max_px=32000, min_dpi=12)`, `set_dot_dpi(dot_text, dpi)`. In **`modules/utility/pyarchinit_matrix_exp.py`**: `_clamp_raster_dpi(dot_path, requested_dpi) -> (dpi, clamped)`, `_render_vector_copies(dot_path, formats=('svg', 'pdf'))`, `_large_matrix_notice(dpi)`, cablati in `HarrisMatrix.export_matrix`, `HarrisMatrix.export_matrix_2`, `ViewHarrisMatrix.export_matrix`, `ViewHarrisMatrix.export_matrix_3`. Misure: layout ortho 1 s a 400 archi, 12 s a 800, >25 min a 2039; polyline 0.5 s; bb 79 873 pt → JPG da 0 byte a 300 dpi (limite cairo 32 767 px). Test `tests/utility/test_matrix_layout_policy.py` (5).
- Docs: `dev_logs/CHANGELOG.md` bilingue; tutorial 03 e 11 in 10 lingue.

### English

**Large-DB fixes: node_uuid backfill lock, US sheet PDF with hundreds of relationships, Harris matrix above 600 edges** — pyarchinit tag `large-relations-5.13.12-alpha` (branch `Stratigraph_00001`, commit `8ef4347c`); the PDF and matrix fixes also shipped on `master` as **4.9.11** (tag `v4.9.11`, commit `26adb90b`). All found on an 11 MB SQLite DB with 1311 SU and two hubs with ~545 relationships each.

- **`scripts/migrations/_2026_05_node_uuid_backfill_lib.py`**: `backfill_uuids()` reflected the PKs with `inspect(handle.engine)` (a second pooled connection) inside `engine.begin()`; once the SQLite page cache spilled the writer escalated to an EXCLUSIVE lock and the reflection waited on the same transaction → `OperationalError: database is locked`. Now `inspect(conn)` on the transaction connection; `add_columns()` calls `_columns_of()` before opening the transaction. Test `tests/migrations/test_node_uuid_backfill.py::test_backfill_survives_page_cache_spill` (`PRAGMA cache_size=1`).
- **`modules/utility/pyarchinit_exp_USsheet_pdf.py`**: new constants `MAX_INLINE_RAPPORTI = 80`, `MAX_INLINE_RAPPORTI_INDEX = 40`, `ANNEX_TARGETS_PER_ROW = 60`, `_RAPPORTI_I18N` dictionary (it/en/de/fr/es); helper `_cap_rapporti(obj, limit, more_fmt)`; methods `single_US_pdf_sheet.cap_rapporti_for_sheet(lang)` (called after `unzip_rapporti_stratigrafici*()` in `create_sheet_archeo3_usm_fields_2` / `create_sheet_en` / `create_sheet_de`) and `single_US_pdf_sheet.create_rapporti_annex(lang) -> list[Flowable]` (annex with one row per 60 SU, `[]` when nothing was capped); every `build_US_sheets*` appends the annex after the sheet; `US_index_pdf_sheet.getTable*` cap at 40. Fixes `reportlab.platypus.doctemplate.LayoutError: Flowable ... too large on page` (rows 13-22 locked by SPANs; `Table(splitInRow=1)` rejected: one line per page). Tests `tests/utility/test_us_pdf_rapporti_overflow.py` (11).
- **New module `modules/utility/matrix_layout_policy.py`** (pure, no Qt): `LARGE_MATRIX_EDGES = 600`, `LARGE_GRAPH_ATTRS`, `is_large_matrix(n_edges)`, `apply_large_graph_policy(graph_attr, n_edges)` (`splines=ortho → polyline`, `nodesep=0.3`, `ranksep=1`), `laid_out_size_points(dot_text)`, `safe_raster_dpi(dot_text, requested_dpi, max_px=32000, min_dpi=12)`, `set_dot_dpi(dot_text, dpi)`. In **`modules/utility/pyarchinit_matrix_exp.py`**: `_clamp_raster_dpi(dot_path, requested_dpi) -> (dpi, clamped)`, `_render_vector_copies(dot_path, formats=('svg', 'pdf'))`, `_large_matrix_notice(dpi)`, wired into `HarrisMatrix.export_matrix`, `HarrisMatrix.export_matrix_2`, `ViewHarrisMatrix.export_matrix`, `ViewHarrisMatrix.export_matrix_3`. Measurements: ortho layout 1 s at 400 edges, 12 s at 800, >25 min at 2039; polyline 0.5 s; bb 79 873 pt → 0-byte JPG at 300 dpi (cairo limit 32 767 px). Tests `tests/utility/test_matrix_layout_policy.py` (5).
- Docs: bilingual `dev_logs/CHANGELOG.md`; tutorials 03 and 11 in 10 languages.

---

## [rapporti-blank-rows-5.13.11] — 2026-08-21

### Italiano

**Fix righe vuote nei rapporti stratigrafici + riparazione DB** — pyarchinit tag `rapporti-blank-rows-5.13.11-alpha` (ramo `Stratigraph_00001`, commit `4718a092`); stesso fix rilasciato su `master` come **4.9.10** (tag `v4.9.10`, commit `7de23e74`). La tabella **Rapporti stratigrafici** del primo record del DB (US 1) accumulava righe `['', '', '', '']` che si moltiplicavano (~×3 a sessione; un DB utente è arrivato a 78 674 righe vuote) perché `tableInsertData` rimuoveva al massimo 4 righe prima del ricaricamento e `table2dict(preserve_empty=True)` serializzava le righe residue.

- **`tabs/US_USM.py`**: `tableInsertData` ora svuota la griglia con `clearContents()` + `setRowCount(0)`; `table2dict` non emette mai una riga tutta vuota (righe parziali come `['Copre', '2', '', '']` preservate). Stesso loop corretto in `tabs/Schedaind.py`, `tabs/Tomba.py`, `tabs/Tafonomia.py`, `tabs/UT.py`, `tabs/Image_viewer.py`.
- **Nuovo modulo** `scripts/migrations/_2026_08_rapporti_blank_rows_lib.py`: `is_blank_row(row)`, `strip_blank_rows(value) -> (new_value, removed)`, `repair_blank_rapporti(handle, *, dry_run=True) -> RepairResult` (`rows_scanned`, `rows_changed`, `blank_rows_removed`, `details: list[RowChange]`, `summary()`); cross-backend via `DbHandle`, una transazione, idempotente. CLI `scripts/migrations/2026_08_rapporti_blank_rows.py` (`--dry-run/--apply/--rollback`, backup automatico).
- **`pyarchinitPlugin.py`**: nuova voce `Migrazioni → Ripara rapporti vuoti` (`actionRapportiBlankRows`, handler `_run_rapporti_blank_rows_repair`: anteprima dry-run, conferma, backup, apply, riepilogo).
- Su `master` (SQLAlchemy 1.4) la lib è standalone: `modules/utility/rapporti_repair.py` (stesse funzioni + `sqlite_path_of`, `backup_sqlite`), CLI `scripts/repair_rapporti.py`, voce di menu "Ripara rapporti vuoti" (`_init_repair_menu`, `runRapportiRepair`).
- Test: `tests/utility/test_us_rapporti_table.py` (6) + `tests/migrations/test_rapporti_blank_rows.py` (5); tutorial 03 in 10 lingue; `dev_logs/CHANGELOG.md` bilingue.

### English

**Blank stratigraphic-relationship rows fix + DB repair** — pyarchinit tag `rapporti-blank-rows-5.13.11-alpha` (branch `Stratigraph_00001`, commit `4718a092`); the same fix shipped on `master` as **4.9.10** (tag `v4.9.10`, commit `7de23e74`). The **Rapporti stratigrafici** table of the first DB record (US 1) accumulated `['', '', '', '']` rows that multiplied (~×3 per session; one user DB reached 78 674 blank rows) because `tableInsertData` removed at most 4 rows before reloading and `table2dict(preserve_empty=True)` serialized the leftovers.

- **`tabs/US_USM.py`**: `tableInsertData` now empties the grid with `clearContents()` + `setRowCount(0)`; `table2dict` never emits an all-blank row (partial rows such as `['Copre', '2', '', '']` preserved). Same loop fixed in `tabs/Schedaind.py`, `tabs/Tomba.py`, `tabs/Tafonomia.py`, `tabs/UT.py`, `tabs/Image_viewer.py`.
- **New module** `scripts/migrations/_2026_08_rapporti_blank_rows_lib.py`: `is_blank_row(row)`, `strip_blank_rows(value) -> (new_value, removed)`, `repair_blank_rapporti(handle, *, dry_run=True) -> RepairResult` (`rows_scanned`, `rows_changed`, `blank_rows_removed`, `details: list[RowChange]`, `summary()`); cross-backend via `DbHandle`, single transaction, idempotent. CLI `scripts/migrations/2026_08_rapporti_blank_rows.py` (`--dry-run/--apply/--rollback`, auto-backup).
- **`pyarchinitPlugin.py`**: new entry `Migrazioni → Ripara rapporti vuoti` (`actionRapportiBlankRows`, handler `_run_rapporti_blank_rows_repair`: dry-run preview, confirm, backup, apply, summary).
- On `master` (SQLAlchemy 1.4) the lib is standalone: `modules/utility/rapporti_repair.py` (same functions + `sqlite_path_of`, `backup_sqlite`), CLI `scripts/repair_rapporti.py`, menu entry "Ripara rapporti vuoti" (`_init_repair_menu`, `runRapportiRepair`).
- Tests: `tests/utility/test_us_rapporti_table.py` (6) + `tests/migrations/test_rapporti_blank_rows.py` (5); tutorial 03 in 10 languages; bilingual `dev_logs/CHANGELOG.md`.

---

## [home-pyarchinit5-5.13.10] — 2026-06-27

### Italiano

**Cartella dati del ramo pyArchInit 5 → `~/pyarchinit_5`** — pyarchinit tag `home-pyarchinit5-5.13.10-alpha` (ramo `Stratigraph_00001`). Il ramo ora salva tutti i suoi dati (config.cfg, database, export, backup, paradata, `bin/` con gli strumenti AI) in `~/pyarchinit_5/`, lasciando intatto `~/pyarchinit/` usato dal pyArchInit "classico" (master). Il nome della cartella del plugin resta `pyarchinit`.

- **Resolver unico** `modules/utility/pyarchinit_home.py` (dependency-free): `pyarchinit_home()`, `pyarchinit_home_bin()`, `legacy_pyarchinit_home()`, `migrate_db_folder()`, `should_offer_migration()`. Override con la variabile d'ambiente `PYARCHINIT_HOME` (vuota = default). `__init__.py` imposta `os.environ['PYARCHINIT_HOME']` all'import (autorità più precoce). ~50 percorsi home hardcoded (famiglia `bin/`, backup, paradata, llm_providers/pottery/SAM, script di migrazione, stringhe utente, script TMA) instradati tutti sul resolver. `modules/s3dgraphy/sync/_workspace.py` resta import-clean (legge la env var direttamente).
- **Migrazione al primo avvio.** Se `~/pyarchinit_5/pyarchinit_DB_folder/config.cfg` non esiste ma quello legacy sì, un dialog propone di copiare `pyarchinit_DB_folder` (config + database) dal vecchio `~/pyarchinit`; `bin/` (venv/modelli AI) NON viene copiato (va reinstallato o copiato a mano).
- **Fix:** `install_dir()` ora viene eseguito incondizionatamente a ogni avvio (idempotente) perché la cartella base può essere pre-creata da altri percorsi (mkdir del workspace paradata, `makedirs(bin)`, refresh dei file di manutenzione) — altrimenti sottocartelle e DB di esempio non venivano creati e il dialog non appariva. Gate della migrazione agganciato alla presenza di `config.cfg`, non all'esistenza della cartella base.
- Tutorial aggiornati in 10 lingue (`01_config*`); 13 test del resolver.

### English

**pyArchInit 5 branch data folder → `~/pyarchinit_5`** — pyarchinit tag `home-pyarchinit5-5.13.10-alpha` (branch `Stratigraph_00001`). The branch now stores all of its data (config.cfg, databases, exports, backups, paradata, the `bin/` AI tooling) in `~/pyarchinit_5/`, leaving `~/pyarchinit/` — used by the classic pyArchInit (master) — untouched. The plugin folder name stays `pyarchinit`.

- **Single resolver** `modules/utility/pyarchinit_home.py` (dependency-free): `pyarchinit_home()`, `pyarchinit_home_bin()`, `legacy_pyarchinit_home()`, `migrate_db_folder()`, `should_offer_migration()`. Override via the `PYARCHINIT_HOME` env var (empty = default). `__init__.py` sets `os.environ['PYARCHINIT_HOME']` at import (earliest authority). ~50 hardcoded home-path literals (the `bin/` family, backups, paradata, llm_providers/pottery/SAM, migration scripts, user strings, TMA script) all routed through the resolver. `modules/s3dgraphy/sync/_workspace.py` stays import-clean (reads the env var directly).
- **First-run migration.** If `~/pyarchinit_5/pyarchinit_DB_folder/config.cfg` is missing but the legacy one exists, a dialog offers to copy `pyarchinit_DB_folder` (config + databases) from the old `~/pyarchinit`; `bin/` (AI venvs/models) is NOT copied (reinstall or copy by hand).
- **Fix:** `install_dir()` now runs unconditionally on every startup (idempotent) because the base folder can be pre-created by other paths (paradata workspace mkdir, `makedirs(bin)`, maintenance-files refresh) — otherwise subfolders and the example DB were not created and the dialog never appeared. The migration gate is keyed on `config.cfg` presence, not base-dir existence.
- Tutorials updated in 10 languages (`01_config*`); 13 resolver tests.

---

## [import-hook-scope-5.13.9.3] — 2026-06-25

### Italiano

**Hook `ON CONFLICT` dell'import confinati al solo import** — pyarchinit tag `import-hook-scope-5.13.9.3-alpha`; fix lato plugin (`gui/pyarchinitConfigDialog.py`). Le opzioni di import (ignora/aggiorna/abort duplicati) usano hook globali `@compiles(Insert)` che aggiungono `ON CONFLICT`/`OR IGNORE` a ogni INSERT. Venivano registrati in `check()` (eseguito al cambio checkbox **e all'apertura del dialog**) e **mai rimossi** → aprire la configurazione con un'opzione spuntata "contaminava" tutti gli insert della sessione (causa anche dell'errore `ON CONFLICT` sulle tabelle media). Approccio A: `check()` è ora no-op; gli hook stanno in `_install_import_conflict_hook()` e un wrapper su `on_pushButton_import_pressed` li installa solo per la durata dell'import e li rimuove in `finally` con `sqlalchemy.ext.compiler.deregister(Insert)` (anche su errore/`return`). L'import geometrie gira con INSERT normali.

### English

**Import `ON CONFLICT` hooks scoped to the import only** — pyarchinit tag `import-hook-scope-5.13.9.3-alpha`; plugin-only fix (`gui/pyarchinitConfigDialog.py`). The import dedup options (ignore/replace/abort) use global `@compiles(Insert)` hooks that append `ON CONFLICT`/`OR IGNORE` to every INSERT. They were registered in `check()` (run on checkbox change **and at dialog init**) and **never removed** → opening the config with an option ticked leaked the clause onto every later insert in the session (also the cause of the media-table `ON CONFLICT` error). Approach A: `check()` is now a no-op; the hooks live in `_install_import_conflict_hook()` and a wrapper on `on_pushButton_import_pressed` installs them for the import only and removes them in a `finally` via `sqlalchemy.ext.compiler.deregister(Insert)` (even on error/`return`). Geometry import runs with stock INSERTs.

---

## [webdav-media-5.13.9.2] — 2026-06-24

### Italiano

**Media WebDAV end-to-end (upload + path raddoppiato + download)** — pyarchinit tag `webdav-media-5.13.9.2-alpha`; fix lato plugin (`modules/storage/webdav_backend.py`, `modules/utility/remote_image_loader.py` + tuple di prefissi remoti in 10 file).

- **Upload.** `webdavclient3` esegue un controllo di esistenza interno (PROPFIND) prima di ogni `list`/`upload`; alcuni server (es. Synology :5006) rispondono "non esiste" anche per risorse esistenti e scrivibili → upload fallito con `RemoteParentNotFound` (`Failed to upload original file, using local path`). `WebDAVBackend.connect()` ora imposta `disable_check=True`; `ensure_directory()` non dipende più dal `check()` rotto; `connect()`/`write()` loggano l'eccezione reale invece di un `return False` muto.
- **Path raddoppiato.** Le liste di prefissi remoti nei controlli di percorso (`is_remote_url` + rami inline) omettevano `webdav://` (e gdrive/dropbox/s3/r2/sftp): un `path_resize` già completo non veniva riconosciuto → base anteposta due volte. Corrette tutte (30 occorrenze + `is_remote_url`).
- **Download per la visualizzazione.** `load_pixmap` scaricava i remoti con `requests.get` (che non parla `webdav://`); aggiunto `is_storage_backend_path` + `_download_via_storage` (lettura via `StorageManager`), per miniature e anteprima a tutto schermo.

### English

**WebDAV media end-to-end (upload + doubled path + download)** — pyarchinit tag `webdav-media-5.13.9.2-alpha`; plugin-only fixes (`modules/storage/webdav_backend.py`, `modules/utility/remote_image_loader.py` + remote-prefix tuples in 10 files).

- **Upload.** `webdavclient3` runs an internal existence check (PROPFIND) before every `list`/`upload`; some servers (e.g. Synology :5006) answer "not found" even for existing, writable resources → upload failed with `RemoteParentNotFound` (`Failed to upload original file, using local path`). `WebDAVBackend.connect()` now sets `disable_check=True`; `ensure_directory()` no longer relies on the broken `check()`; `connect()`/`write()` log the real exception instead of a silent `return False`.
- **Doubled path.** The remote-prefix lists in the path checks (`is_remote_url` + inline branches) omitted `webdav://` (and gdrive/dropbox/s3/r2/sftp): an already-complete `path_resize` was not recognized → base prepended twice. All fixed (30 occurrences + `is_remote_url`).
- **Download for display.** `load_pixmap` fetched remotes via `requests.get` (which cannot speak `webdav://`); added `is_storage_backend_path` + `_download_via_storage` (read through the `StorageManager`), covering thumbnails and the full-size viewer.

---

## [pg-onconflict-quote-5.13.9.1] — 2026-06-24

### Italiano

**Fix: `ON CONFLICT` non quotato rompe l'inserimento media su PostgreSQL** — pyarchinit tag `pg-onconflict-quote-5.13.9.1-alpha`; fix lato plugin (`gui/pyarchinitConfigDialog.py`). Le opzioni di import (ignora/aggiorna/abort duplicati) registrano hook globali `@compiles(Insert)` che accodano `ON CONFLICT (...)` a ogni INSERT. Le varianti **ignore** e **abort** interpolavano i nomi colonna non quotati → per il PK camelCase `media_to_entity_table.id_mediaToEntity` PostgreSQL ripiega in minuscolo (`id_mediatoentity`) → `UndefinedColumn` aggiungendo un'immagine. Ora usano `compiler.preparer.quote(...)` (la variante **replace** era già a posto). NB gli hook sono globali e persistono per l'intera sessione QGIS → riavviare QGIS per scaricare l'hook già registrato.

### English

**Fix: unquoted `ON CONFLICT` breaks media insert on PostgreSQL** — pyarchinit tag `pg-onconflict-quote-5.13.9.1-alpha`; plugin-only fix (`gui/pyarchinitConfigDialog.py`). The import options (ignore/replace/abort duplicates) register global `@compiles(Insert)` hooks that append `ON CONFLICT (...)` to every INSERT. The **ignore** and **abort** variants interpolated column names unquoted → for the camelCase PK `media_to_entity_table.id_mediaToEntity` PostgreSQL folds to lowercase (`id_mediatoentity`) → `UndefinedColumn` when adding an image. Both now use `compiler.preparer.quote(...)` (the **replace** variant was already fixed). Note the hooks are global and persist for the whole QGIS session → restart QGIS to drop an already-registered hook.

---

## [webdav-ssl-5.13.9] — 2026-06-24

### Italiano

**WebDAV: opzione "Verify SSL" per server con certificato self-signed** — pyarchinit tag `webdav-ssl-5.13.9-alpha`; fix lato plugin (`gui/remote_storage_dialog.py`, `modules/storage/credentials.py`, `modules/storage/webdav_backend.py`) + tutorial config (10 lingue).

- **Connessione ai server self-signed.** Con un server WebDAV su IP nudo o porta HTTPS non standard (certificato auto-firmato) la connessione falliva **in silenzio**: `webdavclient3` usa `requests`, che rifiuta i certificati non validi, e `WebDAVBackend.connect()` cattura l'eccezione restituendo `False`. Il tab **WebDAV** di *Remote Storage Config* ha ora un menu **"Verify SSL"** (Yes = verifica, default; No = certificati self-signed).
- **Propagazione.** Il valore è salvato in `pyarchinit/storage/webdav/verify_ssl` e arriva al backend tramite `CredentialsManager` (nuova chiave `verify_ssl` in `ENV_NAMES[WEBDAV]`, anche via env `PYARCHINIT_WEBDAV_VERIFY_SSL`). `WebDAVBackend.connect()` imposta `client.verify` di conseguenza e silenzia gli `InsecureRequestWarning` quando la verifica è off. Default invariato (verifica attiva).

### English

**WebDAV: "Verify SSL" option for servers with a self-signed certificate** — pyarchinit tag `webdav-ssl-5.13.9-alpha`; plugin-only fixes (`gui/remote_storage_dialog.py`, `modules/storage/credentials.py`, `modules/storage/webdav_backend.py`) + config tutorial (10 languages). With a WebDAV server on a bare IP or non-standard HTTPS port (self-signed certificate) the connection failed **silently**: `webdavclient3` uses `requests`, which rejects invalid certificates, and `WebDAVBackend.connect()` swallowed the exception and returned `False`. The **WebDAV** tab of *Remote Storage Config* now has a **"Verify SSL"** menu (Yes = verify, default; No = self-signed certificates). The value is stored in `pyarchinit/storage/webdav/verify_ssl` and reaches the backend via `CredentialsManager` (new `verify_ssl` key in `ENV_NAMES[WEBDAV]`, also via the `PYARCHINIT_WEBDAV_VERIFY_SSL` env var); `WebDAVBackend.connect()` sets `client.verify` accordingly and silences urllib3's `InsecureRequestWarning` when verification is off. Default unchanged (verification on).

---

## [palimpsest-5.13.8] — 2026-06-18

### Italiano

**RAG embeddings: OpenAI se disponibile / fastembed offline + shim Pillow.Resampling** — pyarchinit tag `palimpsest-5.13.8-alpha`; fix lato plugin (`modules/utility/llm_providers.py`, `requirements.txt`).

- **Selezione embeddings (Opzione B).** Con un provider di chat senza API di embeddings (es. **Anthropic**) o un server locale senza modello di embedding, `LLMProviderManager.build_embeddings` usa gli **embeddings OpenAI se è salvata una chiave OpenAI** (`get_api_key(OPENAI)` → `~/pyarchinit/bin/gpt_api_key.txt`, letta indipendentemente dal provider di chat — la chiave Anthropic non è mai inviata a OpenAI); **solo se non c'è chiave OpenAI** ricade su **fastembed** offline. `embeddings_signature` rispecchia la priorità: la cache FAISS si ricostruisce se cambia la disponibilità della chiave.
- **Shim `PIL.Image.Resampling`.** Le trasformazioni immagine di fastembed usano `PIL.Image.Resampling` (Pillow ≥ 9.1); alcune build di QGIS impacchettano un Pillow più vecchio → `module 'PIL.Image' has no attribute 'Resampling'`. `build_embeddings` ora applica uno shim (`_ensure_pil_resampling`) prima di importare fastembed (IntEnum mappato sulle costanti legacy). Pin `Pillow>=9.1.0` in `requirements.txt`.

### English

**RAG embeddings: OpenAI when available / offline fastembed + Pillow.Resampling shim** — pyarchinit tag `palimpsest-5.13.8-alpha`; plugin-only fixes (`modules/utility/llm_providers.py`, `requirements.txt`). With a chat provider that has no embeddings API (e.g. **Anthropic**) or a local server without an embedding model, `LLMProviderManager.build_embeddings` uses **OpenAI embeddings when an OpenAI key is saved** (`get_api_key(OPENAI)` → `~/pyarchinit/bin/gpt_api_key.txt`, read independently of the chat provider — the Anthropic key is never sent to OpenAI); **only when no OpenAI key exists** it falls back to offline **fastembed**. `embeddings_signature` mirrors this priority so the FAISS cache rebuilds when key availability changes. Also a `PIL.Image.Resampling` shim (`_ensure_pil_resampling`) applied before importing fastembed so it works on QGIS shipping Pillow < 9.1 (the image transforms need the enum added in Pillow 9.1), plus a `Pillow>=9.1.0` pin.

---

## [palimpsest-5.13.7] — 2026-06-18

### Italiano

**RAG: embeddings per provider + fallback offline fastembed** — pyarchinit tag `palimpsest-5.13.7-alpha`; fix lato plugin (`tabs/US_USM.py`, `modules/utility/llm_providers.py`, `requirements.txt`).

- **Il RAG funziona con tutti i provider.** Con provider **Anthropic** il RAG dava `Error code: 401 - Incorrect API key provided: sk-ant-…` perché gli embeddings (indice FAISS) venivano sempre richiesti a OpenAI passando la chiave Anthropic (Anthropic **non ha** un'API di embeddings). `_get_embeddings` (3 copie) ora delega a `LLMProviderManager.build_embeddings`, che sceglie il backend per provider: **OpenAI** → embeddings OpenAI; **Ollama / LM Studio** → modello di embedding locale se caricato; altri/locale-senza-modello → fallback (vedi 5.13.8). La chiave del provider non è più inoltrata a OpenAI.
- **Cache FAISS legata al backend** via `embeddings_signature` (in memoria e su disco) e nuova dipendenza `fastembed>=0.3.0` per il fallback offline.

### English

**RAG: per-provider embeddings + offline fastembed fallback** — pyarchinit tag `palimpsest-5.13.7-alpha`; plugin-only fixes (`tabs/US_USM.py`, `modules/utility/llm_providers.py`, `requirements.txt`). Under the **Anthropic** provider the RAG raised `Error code: 401 - Incorrect API key provided: sk-ant-…` because embeddings (FAISS index) were always requested from OpenAI while passing the Anthropic key (Anthropic has **no** embeddings API). `_get_embeddings` (3 copies) now delegates to `LLMProviderManager.build_embeddings`, which picks the backend by provider: **OpenAI** → OpenAI embeddings; **Ollama / LM Studio** → local embedding model when loaded; others / local-without-model → fallback (see 5.13.8). The provider key is no longer forwarded to OpenAI. The FAISS cache is keyed by backend via `embeddings_signature` (in-memory and on-disk); adds the `fastembed>=0.3.0` dependency for the offline fallback.

---

## [palimpsest-5.13.6] — 2026-06-18

### Italiano

**Compatibilità langchain 1.x (Windows / QGIS 4.x) + tutorial** — pyarchinit tag `palimpsest-5.13.6-alpha`; fix lato plugin (`tabs/US_USM.py`, `requirements.txt`) + documentazione (tutorial 37 e 30). Nessuna modifica a palimpsestr o agli `.rsx` (byte-identici).

- **Compatibilità langchain 1.x (Windows / QGIS 4.x).** Su Python ≥ 3.10 il plugin installa la linea **langchain 1.x**, che ha rimosso gli shim legacy: `langchain.text_splitter` non esiste più (→ `No module named 'langchain.text_splitter'` all'avvio del RAG) e `Tool` non è più riesportato da `langchain.agents` (→ `cannot import name 'Tool' from 'langchain.agents'` in fase di report). Gli import in `tabs/US_USM.py` sono stati portati ai percorsi canonici `langchain_text_splitters`, `langchain_core.tools`, `langchain_core.callbacks`, `langchain_core.prompts`, `langchain_core.messages`, con fallback ai vecchi percorsi per langchain 0.3.x (QGIS 3.x / Python 3.9). Le chain/memory legacy (`RetrievalQA`, `ConversationSummaryMemory`), spostate in `langchain-classic` nella 1.x, usano un fallback `try/except`; aggiunta la dipendenza `langchain-classic>=1.0.0; python_version>="3.10"` a `requirements.txt`.
- **Documentazione**: Tutorial 37 (palinsesto) aggiornato in 10 lingue con la nota sul report AI (provider, errori chiari, QGIS 3.x/4.x) e il rimando alla query AI sul DB; Tutorial 30 (AI Query Database) aggiornato in 5 lingue con la sezione di troubleshooting per l'errore di import langchain.

### English

**langchain 1.x compatibility (Windows / QGIS 4.x) + tutorials** — pyarchinit tag `palimpsest-5.13.6-alpha`; plugin fixes (`tabs/US_USM.py`, `requirements.txt`) + documentation (tutorials 37 and 30). No palimpsestr or `.rsx` change (byte-identical). On Python ≥ 3.10 the plugin installs the **langchain 1.x** line, which removed the legacy shims: `langchain.text_splitter` is gone (→ `No module named 'langchain.text_splitter'` when the RAG starts) and `Tool` is no longer re-exported from `langchain.agents` (→ `cannot import name 'Tool' from 'langchain.agents'` during report generation). Imports in `tabs/US_USM.py` were moved to the canonical `langchain_text_splitters` / `langchain_core.{tools,callbacks,prompts,messages}` paths, with fallbacks to the old paths for langchain 0.3.x (QGIS 3.x / Python 3.9). Legacy chains/memory (`RetrievalQA`, `ConversationSummaryMemory`), moved to `langchain-classic` in 1.x, use a `try/except` fallback, and `langchain-classic>=1.0.0; python_version>="3.10"` was added to `requirements.txt`. Docs: Tutorial 37 (palimpsest) updated in 10 languages (AI report note + cross-reference); Tutorial 30 (AI Query Database) updated in 5 languages with a langchain-import troubleshooting section.

---

## [palimpsest-5.13.5] — 2026-06-17

### Italiano

**Funzioni AI/RAG: provider Anthropic e robustezza** — pyarchinit tag `palimpsest-5.13.5-alpha`; soli fix lato plugin (`tabs/US_USM.py`, `modules/utility/llm_providers.py`). Nessuna modifica a palimpsestr o agli `.rsx` (byte-identici).

- **Fix AI/RAG**: streaming agnostico al provider (OpenAI/Anthropic/Ollama/LM Studio) via `self.llm.stream()`; errori dell'SDK non più mascherati in `LLMProviderManager._annotate_error` (tipo preservato solo se ricostruibile, altrimenti `RuntimeError`); risoluzione del **sito corrente** nel RAG; **materiali reali** iniettati da `raw_data`; export **PDF** del report (PNG del grafico cancellato dopo `doc.build()`); grafico a torta che accetta sia `x/y` sia `labels/values`.

### English

**AI/RAG features: Anthropic provider & robustness** — pyarchinit tag `palimpsest-5.13.5-alpha`; plugin-only fixes (`tabs/US_USM.py`, `modules/utility/llm_providers.py`). No palimpsestr or `.rsx` change (byte-identical). Provider-agnostic streaming via `self.llm.stream()`; unmasked SDK errors in `LLMProviderManager._annotate_error` (type kept only when reconstructible, else `RuntimeError`); current-site resolution in the RAG; real materials injected from `raw_data`; PDF report export (chart PNG deleted after `doc.build()`); pie chart accepting both `x/y` and `labels/values`.

---

## [palimpsest-5.13.4] — 2026-06-17

### Italiano

**Coordinate puntuali dei reperti (piece-plotting)** — richiede palimpsestr **≥ 0.23.0**; nessuna modifica al codice del plugin (i 3 `.rsx` restano byte-identici a `qgis/processing/*.rsx`).

- **palimpsestr 0.23.0** (`enzococca/palimpsestr`, `R/db_connect.R`, commit `f2b3031`): `read_pyarchinit()` usa le coordinate **puntuali** di un reperto quando esso è disegnato come punto nel layer `pyarchinit_reperti` — abbinamento via la vista `pyarchinit_reperti_view` (sito + `numero_inventario` = `id_rep`). Vengono usate la x, y del punto e la z dalla colonna `quota` (o dalla Z della geometria), **al posto del centroide del poligono US**. I reperti senza punto mantengono il centroide US. Nuovi parametri: `reperti_table` (default `"pyarchinit_reperti"`) e `reperti_geometry`; lettura via sf/GDAL (SpatiaLite + PostGIS). Test: nuovo Ciclo 7 (`tests/testthat/test-read-pyarchinit.R`).
- **pyArchInit**: dà **risoluzione spaziale a livello di reperto** dove il piece-plotting è disponibile, attenuando il limite del centroide US. Tutorial 37 aggiornato in 10 lingue. Nessuna modifica agli `.rsx` (byte-identici a upstream).

### English

**Piece-plotted find coordinates** — requires palimpsestr **≥ 0.23.0**; no plugin code change (the 3 `.rsx` stay byte-identical to `qgis/processing/*.rsx`). In palimpsestr 0.23.0 (`enzococca/palimpsestr`, `R/db_connect.R`, commit `f2b3031`), `read_pyarchinit()` uses a find's **point** coordinates when it is drawn as a point in the `pyarchinit_reperti` layer — matched via the `pyarchinit_reperti_view` join (site + `numero_inventario` = `id_rep`). The point's x, y and z (from the `quota` column or the geometry Z) are used **instead of the US polygon centroid**; finds without a point keep the US centroid. New parameters `reperti_table` (default `"pyarchinit_reperti"`) and `reperti_geometry`; read via sf/GDAL (SpatiaLite + PostGIS); new test Cycle 7. On the pyArchInit side this gives find-level spatial resolution where piece-plotting is available, mitigating the US-centroid limitation. Tutorial 37 updated in 10 languages; the `.rsx` are unchanged (byte-identical to upstream).

---

## [palimpsest-5.13.3] — 2026-06-15

### Italiano

**Lettura del taf spostata in `read_pyarchinit` (upstream)** — pyarchinit tag `palimpsest-5.13.3-alpha`; richiede palimpsestr **≥ 0.22.1**.

- **palimpsestr 0.22.1** (`enzococca/palimpsestr`, `R/db_connect.R`): `read_pyarchinit()` legge il punteggio tafonomico per US dalla colonna `taf` di `palimpsest_chronology` quando l'argomento `taf` è `NULL` (default 0.5 per le US senza valore); l'argomento `taf` esplicito ha la precedenza. Con test (`tests/testthat/test-read-pyarchinit.R`).
- **`tabs/Palimpsest.py`**: rimosso il blocco taf pyArchInit-local da `SEF_FACTS_R` e dai 3 `.rsx` Processing (`r:palimpsestrfit/intrusions/report`), che tornano **byte-identici** a `qgis/processing/*.rsx`. Il taf è ora applicato a monte da `read_pyarchinit`, quindi onorato uniformemente da fit/intrusioni/report/report AI.

### English

**taf reading moved to `read_pyarchinit` (upstream)** — pyarchinit tag `palimpsest-5.13.3-alpha`; requires palimpsestr **≥ 0.22.1**. In palimpsestr 0.22.1, `read_pyarchinit()` reads the per-US taphonomic score from the `taf` column of `palimpsest_chronology` when the `taf` argument is `NULL` (0.5 default; explicit `taf` still wins), with tests. The pyArchInit-local taf block is removed from `SEF_FACTS_R` and the three Processing `.rsx`, which are byte-identical to `qgis/processing/*.rsx` again; taf is now applied upstream and honoured uniformly by fit/intrusions/report and the AI report.

---

## [palimpsest-5.13.2] — 2026-06-15

### Italiano

**Punteggio tafonomico (taf) per US** — pyarchinit tag `palimpsest-5.13.2-alpha`.

- **`tabs/Palimpsest.py` — `PalimpsestChronologyDialog`** diventa un editor *Cronologia & tafonomia* per US: `_load_existing` ora precarica **tutte** le US del sito da `us_table` (colonne read-only Periodo + N. reperti da `inventario_materiali`/`pottery`) e fonde i valori salvati; tabella a 12 colonne con `taf [0-1]`; `_save_edits`/`_collect_rows` salvano solo le righe compilate; `_save_rows`/`_ddl` con nuova colonna `taf` (migrazione `ALTER TABLE` idempotente) e helper `_periodo_str`.
- **taf onorato ovunque**: `SEF_FACTS_R` e i tre `.rsx` Processing (`r:palimpsestrfit/intrusions/report`) leggono il taf per US da `palimpsest_chronology` e sovrascrivono `taf_score` prima di `fit_sef` (blocco pyArchInit-local: gli `.rsx` non più byte-identici a upstream 0.22.0).
- **`tabs/palimpsest_ai_report.py`**: colonna `taf` nelle tabelle cronologia (facts + appendice DOCX/PDF).

### English

**Per-US taphonomic score (taf)** — pyarchinit tag `palimpsest-5.13.2-alpha`. `PalimpsestChronologyDialog` becomes a per-US *Chronology & taphonomy* editor: `_load_existing` pre-loads ALL the site's US from `us_table` (read-only Period + N. finds columns) and merges saved values; 12-column table with a `taf [0-1]` column persisted in a new `taf` column of `palimpsest_chronology` (idempotent `ALTER TABLE`); only filled rows are saved. taf is honoured everywhere — `SEF_FACTS_R` and the three Processing `.rsx` read per-US taf and override `taf_score` before `fit_sef` (a pyArchInit-local block; the `.rsx` are no longer byte-identical to upstream 0.22.0). The AI report shows a `taf` column in the chronology tables.

---

## [palimpsest-5.13.1] — 2026-06-15

### Italiano

**Hotfix scheda Palimpsest + conoscenza del pacchetto negli agenti AI** — pyarchinit tag `palimpsest-5.13.1-alpha`. Consolida i fix post-`palimpsest-5.13.0-alpha` e arricchisce il report AI.

- **`tabs/palimpsest_ai_report.py`**: nuova costante `PALIMPSESTR_KNOWLEDGE` (distillata dal paper *palimpsestR v0.21.0*) iniettata in `_facts_block` → tutti gli agenti; il prompt di sintesi richiede una sezione "Limiti e cautele". Renderer Markdown→DOCX/PDF (`_parse_markdown`, `_inline_runs`, `write_docx`, `write_pdf`) con tabelle reali e figure incorporate; continuazione automatica anti-troncamento in `PalimpsestAIReportWorker._run_agent` (con guard `_supports_meta`); pulsante "Salva PDF".
- **`tabs/Palimpsest.py`**: nuovo driver `SEF_FACTS_R` (sintesi per fase, composizione, diagnostiche, righe OxCal, figure `gg_*`) + `_gather_sef_facts`/`_find_rscript`; `PalimpsestChronologyDialog` ora carica/modifica le date salvate (colonne `start`/`end`, `_load_existing`, `_save_edits`); plot OxCal per-US più descrittivo; motore OxCal persistente.
- **`modules/utility/llm_providers.py`**: `stream_chat(..., meta=...)` opzionale e retro-compatibile, riporta `finish_reason`/`truncated`.

### English

**Palimpsest dialog hotfix + package knowledge in the AI agents** — pyarchinit tag `palimpsest-5.13.1-alpha`. `tabs/palimpsest_ai_report.py` gains `PALIMPSESTR_KNOWLEDGE` (distilled from the palimpsestR v0.21.0 paper) injected into every agent's facts block, a Markdown→DOCX/PDF renderer (`write_docx`/`write_pdf`, real tables + embedded figures), anti-truncation auto-continuation (`_run_agent` + `_supports_meta`) and a "Save PDF" action; `LLMProviderManager.stream_chat` gains an optional, backward-compatible `meta` reporting `finish_reason`/`truncated`. `tabs/Palimpsest.py` adds the `SEF_FACTS_R` facts driver and an editable, self-loading `PalimpsestChronologyDialog` (start/end columns, `_load_existing`/`_save_edits`), a more descriptive per-US OxCal calibration plot, and a persistent OxCal engine. The synthesiser must add a "Limits and caveats" section reflecting the package's documented limitations (horizontal-stratigraphy assumption, resolution-bound inference, interpretive taphonomic score).

---

## [palimpsest] — 2026-06-15

### Italiano

**Scheda Palimpsest (palimpsestr / SEF)** — pyarchinit tag `palimpsest-5.13.0-alpha`. Predecessore: `temporal-paradox-5.12.13-alpha`. Wrapper della libreria R **palimpsestr ≥ 0.22.0** (modello *Stratigraphic Entanglement Field*) via Processing R Provider.

- **`tabs/Palimpsest.py`** (`pyarchinit_Palimpsest`): costanti `FIT_ALG`/`INTRUSIONS_ALG`/`REPORT_ALG`/`CHRONOLOGY_TABLE`; `RSX_SCRIPTS` con i 3 `.rsx` (fit/intrusions/report) embeddati byte-identici alle sorgenti palimpsestr 0.22.0. Nuovi metodi: `run_report`/`_show_report` (report PDF/DOCX + pannello narrativa, validazione magic-byte `%PDF`/`PK\x03\x04`), `_augment_render_env` (discovery pandoc/LaTeX), `_pg_dsn`/`_db_params` (backend PostgreSQL via DSN libpq `PG_connection`), `open_chronology`, `_gather_sef_facts`/`_has_chronology`/`open_ai_report`. `CHRONO_OXCAL_R`: driver Rscript per la calibrazione OxCal con motore **persistente** (`oxcAAR::setOxcalExecutablePath`, dir `~/.pyarchinit/oxcal`, override `PYARCHINIT_OXCAL_DIR`).
- **`PalimpsestChronologyDialog`** (in `Palimpsest.py`): DDL idempotente di `palimpsest_chronology` (SQLite/PostgreSQL), calibrazione live C14→OxCal, import CSV calibrato; upsert per chiave `(sito,area,us)`. `read_pyarchinit()` rileva la tabella e la usa al posto della `datazione` testuale.
- **`tabs/palimpsest_ai_report.py`** (nuovo): `PalimpsestAIReportWorker` (`QThread`) + `PalimpsestAIReportDialog`. Pipeline a 3 agenti (`_methodologist_prompt`/`_analyst_prompt`/`_synthesis_prompt`) su `LLMProviderManager.stream_chat`; `AI_LANGUAGES` (10 lingue), `FIGURE_CAPTIONS`; export DOCX (figure incorporate) / Markdown.
- Icona `resources/icons/palimpsest.svg|png` collegata in `pyarchinitPlugin.py`; dati esempio OxCal in `docs/examples/`; tutorial 37 in 10 lingue + registri `TUTORIALS_METADATA`.

### English

**Palimpsest dialog (palimpsestr / SEF)** — pyarchinit tag `palimpsest-5.13.0-alpha`, after `temporal-paradox-5.12.13-alpha`. Wraps the R library **palimpsestr ≥ 0.22.0** (Stratigraphic Entanglement Field model) through the Processing R Provider. `tabs/Palimpsest.py` adds `REPORT_ALG`/`CHRONOLOGY_TABLE`, a PG-capable embedded `.rsx` set (`PG_connection`), the narrated PDF/DOCX report (`run_report`/`_show_report`, pandoc/LaTeX auto-discovery via `_augment_render_env`, magic-byte validation), the PostgreSQL backend (`_pg_dsn`/`_db_params`), and the OxCal absolute-chronology table via `PalimpsestChronologyDialog` (idempotent DDL, live C14→OxCal calibration with a **persistent** engine through `oxcAAR::setOxcalExecutablePath`, CSV import). New `tabs/palimpsest_ai_report.py` provides a 3-agent descriptive-report pipeline (`PalimpsestAIReportWorker`/`Dialog`) over `LLMProviderManager.stream_chat`, output in 10 languages as DOCX/Markdown, explaining the model/K/threshold choices. Adds a dedicated icon, OxCal sample data, and a 10-language tutorial 37.

---

## [temporal-paradox] — 2026-06-11

### Italiano

**Feature B — Rilevamento paradossi temporali/stratigrafici** (pyarchinit tag `temporal-paradox-5.12.13-alpha`, commit `61b84387`). Predecessore: `genera-continuita-5.12.12-alpha`.

La *Verifica rapporti* ora rileva quando il periodo/fase assegnato a un'unità contraddice la stratigrafia osservata. La stratigrafia è il dato di riferimento → gli auto-fix spostano i **periodi**, non i rapporti. **Confine d'intervallo stretto** (spec §5): "A interamente più antica di B" = `cron_finale(A) < cron_iniziale(B)`; periodi adiacenti che si toccano in un punto = sovrapposti, non paradosso.

**Simboli nuovi/modificati**:

- NEW `modules/utility/temporal_check.py` (Qt-free, DbHandle PG+SQLite):
  - Kind: `TEMPORAL_INVERSION`, `TEMPORAL_CONTEMPORANEITY`, `TEMPORAL_UNEVALUABLE`.
  - `build_chronology(handle, sito)` — `(periodo, fase) → (cron_iniziale, cron_finale)` da `periodizzazione_table`.
  - `load_unit_periods(handle, sito)` — `us → (pi, fi, pf, ff)` da `us_table` (il projector attacca al grafo solo `periodo_iniziale`).
  - `unit_span(periods, chrono)` / `_cron_of` (fallback fase vuota → aggrega sul periodo).
  - `detect_temporal(graph, chrono, unit_periods, *, sito, lang)` — Issues localizzati (it/en/de/es/fr/pt), dedup `seen`, placeholder esclusi via `_real_us`.
  - `solve_fixes(issues, graph, chrono, unit_periods, *, sito)` — euristica di maggioranza greedy single-pass su mappa-periodi in-memory; sposta solo unità **mono-periodo** (`_is_mono`) al periodo a spostamento minimo; gap-fill contemporaneità (kind promosso UNEVALUABLE→CONTEMPORANEITY); pareggio/multi-periodo/no-target → suggerimento.
  - `_violated(role, su, sn)` (stretto, coerente col rilevamento — guida `conflict_score` + tie-break) **separato da** `_fix_satisfies(role, cand, nb)` (rifiuta il confine che tocca per le relazioni d'ordine — guida solo `_best_target_period`).
  - `_build_adjacency` — dedup archi paralleli via set.
- `modules/utility/rapporti_check.py`:
  - `check_rapporti(...)` — nuovi kwarg opzionali `chrono=None, unit_periods=None` (assenti → blocco temporale saltato, retro-compatibile); import lazy di `temporal_check`.
  - `Edit` — nuovo campo `set_fields: tuple = ()`.
  - `apply_edits`/`rollback` — scrittura+snapshot colonne periodo dietro `_PERIOD_COL_WHITELIST` (anti-injection); rollback misto rapporti+periodi atomico.
  - `_L` — nuovi template `t_temporal_*`/`s_temporal_*` (6 lingue).
- `gui/rapporti_check_dialog.py` — `_run` costruisce chrono+unit_periods; `_preview` mostra i `set_fields`; `_apply` auto-backup DB (SQLite + `pg_dump` home-relative) prima delle scritture periodo.

**Test delta**: 24 `test_temporal_check.py` + 15 `test_rapporti_check.py` = **39 passed** (incl. confine-che-tocca in entrambe le direzioni d'arco); suite `tests/sync` **490 passed** (SQLite; residui = PG d'ambiente). AC-2 byte-identical preservato.

### English

**Feature B — Temporal/stratigraphic paradox detection** (pyarchinit tag `temporal-paradox-5.12.13-alpha`, commit `61b84387`). Predecessor: `genera-continuita-5.12.12-alpha`.

*Verifica rapporti* now detects period/phase assignments contradicting observed stratigraphy. Stratigraphy is the reference → auto-fixes move **periods**, not relations. **Strict interval boundary** (spec §5): "A entirely more ancient than B" = `cron_finale(A) < cron_iniziale(B)`; adjacent touching periods = overlap, not a paradox.

**New/changed symbols**: NEW Qt-free `modules/utility/temporal_check.py` (kinds `TEMPORAL_INVERSION`/`TEMPORAL_CONTEMPORANEITY`/`TEMPORAL_UNEVALUABLE`; `build_chronology`, `load_unit_periods`, `unit_span`, `detect_temporal` (localized it/en/de/es/fr/pt), `solve_fixes` (greedy majority heuristic, mono-period only, contemp gap-fill, tie/multi-period/no-target → suggestion); `_violated` (strict, detection-consistent, drives conflict_score+tie-break) split from `_fix_satisfies` (rejects touching boundary for ordered relations, drives `_best_target_period` only); `_build_adjacency` dedups parallel edges). `rapporti_check.py`: `check_rapporti` gains optional `chrono`/`unit_periods` (backward-compatible), `Edit.set_fields`, `apply_edits`/`rollback` write+snapshot period columns behind `_PERIOD_COL_WHITELIST`, new `t_temporal_*`/`s_temporal_*` templates. `gui/rapporti_check_dialog.py`: builds chrono+unit_periods, previews `set_fields`, auto-backups DB before period writes. Tests: 39 temporal/rapporti passed; full `tests/sync` 490 passed (SQLite); AC-2 byte-identical.

---

## [genera-continuita] — 2026-06-11

### Italiano

**Feature A — "Genera continuità" (automatismo schede CON)** (pyarchinit tag `genera-continuita-5.12.12-alpha`, commit `337310d3`). Predecessore: `5.12.11-alpha` (EM export paradata/CON/contemporaneità).

Pulsante esplicito **"Genera continuità"** nel pannello *Verifica rapporti*: per il sito selezionato, scansiona le US/USM con `periodo_iniziale ≠ periodo_finale` e crea/aggiorna idempotentemente una scheda **`CON_<us_madre>`** che copre lo span di periodi della madre, con rapporto di continuità reciproco. Anteprima dry-run, auto-backup, rimozione orfane opt-in.

**Simboli nuovi/modificati**:

- NEW `modules/s3dgraphy/sync/continuity_generator.py` (Qt-free, DbHandle PG+SQLite):
  - Pure: `scan_candidates`, `build_con_record`, `desired_rapporti`, `diff_continuity`; `CONTINUITY_SOURCE_TYPES = {US, USM}`.
  - I/O: `load_site_records`, `load_existing_con`, `apply_plan` (transazionale, `id_us = MAX+1`, `node_uuid` solo se la colonna esiste), `generate_continuity`.
- `modules/s3dgraphy/sync/rapporti.py`:
  - NEW `CONTINUITY_LABELS` (10 lingue) + `continuity_label()`; registrate in `RAPPORTI_SHORTHAND` (forward → `is_after` no-swap, reverse → `is_after` swap → **stesso** edge `CON is_after US`, nessun 2-ciclo). Nessuna modifica a `parse_rapporti`; blocco *candidate for upstream*.
- `gui/rapporti_check_dialog.py` — pulsante "Genera continuità" + flusso anteprima/conferma/backup.

**Test delta**: `test_continuity_generator.py` + `test_continuity_vocab.py` = **44 passed**; suite `tests/sync` **463 passed**. AC-2 byte-identical (il generatore non gira all'export).

### English

**Feature A — "Genera continuità" (CON automatism)** (pyarchinit tag `genera-continuita-5.12.12-alpha`, commit `337310d3`). Predecessor: `5.12.11-alpha`.

Explicit **"Genera continuità"** button in the *Verifica rapporti* panel: scans the selected site's US/USM with `periodo_iniziale ≠ periodo_finale` and idempotently creates/updates a **`CON_<us_madre>`** record spanning the madre's period interval, with reciprocal continuity rapporti, dry-run preview, auto-backup and opt-in orphan removal. **Symbols**: NEW Qt-free `modules/s3dgraphy/sync/continuity_generator.py` (pure `scan_candidates`/`build_con_record`/`desired_rapporti`/`diff_continuity` + I/O `load_site_records`/`load_existing_con`/`apply_plan` (transactional, `id_us = MAX+1`, `node_uuid` only if column exists)/`generate_continuity`; `CONTINUITY_SOURCE_TYPES = {US, USM}`). `rapporti.py`: NEW `CONTINUITY_LABELS` (10 languages) + `continuity_label()`, registered in `RAPPORTI_SHORTHAND` (forward/reverse → the **same** `CON is_after US` edge, no 2-cycle; `parse_rapporti` unchanged; block marked *candidate for upstream*). `gui/rapporti_check_dialog.py`: button + preview/confirm/backup flow. Tests: 44 feature tests passed; full `tests/sync` 463 passed; AC-2 byte-identical (generator never runs at export).

---

## [5.12.11-alpha] — 2026-06-08

### Italiano

**Export EM: paradata connessi, CON visibili, contemporaneità a doppio arco** (branch `Stratigraph_00001`, untagged interim).

- `modules/s3dgraphy/sync/graphml_writer.py`: `_resolve_display_label` — i nodi paradata (DOC/Extractor/Combinar/property) mostrano il valore `us` (`D.1`, `D.1.1`, `C.1`) invece della descrizione.
- Nuovo flag `paradata_as_groups` su `GraphMLExporter.export()` (core s3dgraphy): paradata resi come nodi collegati via `extracted_from`/`combines`/`has_property`/`has_documentation`/`has_data_provenance` invece che raggruppati in folder; `graphml_writer` passa `paradata_as_groups=False` difensivamente (`inspect.signature`).
- Contemporaneità (`has_same_time` e affini) emessa come due archi paralleli senza freccia (core `edge_generator`/`graphml_exporter`).
- Le righe `unita_tipo='CON'` sopravvivono al `graph_projector` (back-fill stratigrafico, label de-doppiata) e rendono come diamanti di continuità; i sintetici `_synth_BR_*` restano soppressi.

**Test delta**: 415 → **419 passed** (+4 in `tests/sync/test_em_export_rendering.py`), zero nuove regressioni. Parte core su ext_libs (stop-gap) + fork branch `fix/em-paradata-export-rendering` (non pushato, PR upstream in attesa).

### English

**EM export: connected paradata, visible CON, double-edge contemporaneity** (branch `Stratigraph_00001`, untagged interim). Paradata labels use the `us` value via `_resolve_display_label` (`modules/s3dgraphy/sync/graphml_writer.py`); new `paradata_as_groups` flag on s3dgraphy `GraphMLExporter.export()` draws paradata as connected nodes (`extracted_from`/`combines`/`has_property`/`has_documentation`/`has_data_provenance`), pyArchInit passes `False` defensively via `inspect.signature`; contemporaneity renders as two parallel no-arrowhead edges; explicit `unita_tipo='CON'` rows survive the projector and render as continuity diamonds while `_synth_BR_*` stay suppressed. Tests 415 → 419 passed (+4 EM tests), no new regressions; core parts in ext_libs stop-gap + fork branch `fix/em-paradata-export-rendering` (not pushed).

---

## [5.12.10-alpha] — 2026-06-08

### Italiano

**Export EM: niente diamanti di continuità auto-generati** (branch `Stratigraph_00001`, untagged interim).

- `modules/s3dgraphy/sync/graphml_writer.py`: la chiamata a `GraphMLExporter.export()` passa `continuity_diamonds=False` quando supportato (check difensivo `inspect.signature` — un ext_libs ri-vendorizzato senza il parametro non crasha).
- `ext_libs/s3dgraphy` (stop-gap live, git-ignored): flag `continuity_diamonds` su `export()` + skip paradata in `materialize_continuity`.

**Verifica**: 0 occorrenze `_synth_BR_` nel `.graphml` esportato. Suite `tests/sync` **415 passed**.

### English

**EM export: no auto continuity diamonds** (branch `Stratigraph_00001`, untagged interim). `graphml_writer` now passes `continuity_diamonds=False` to `GraphMLExporter.export()` when supported (defensive `inspect.signature` check); the ext_libs side (flag on `export()` + paradata skip in `materialize_continuity`) is a live stop-gap pending the upstream PR. Continuity stays modelled via explicit `unita_tipo='CON'` rows. Headless: 0 `_synth_BR_` in the export. Suite 415 passed.

---

## [5.12.9-alpha] — 2026-06-08

### Italiano

**Export EM: edge paradata tipizzati + USV/SF connessi** (branch `Stratigraph_00001`, untagged interim).

- NEW `modules/s3dgraphy/sync/paradata_edge_resolver.py` + post-pass in `graph_projector.populate_graph`: ri-tipizza gli edge `generic_connection` (shorthand EM `>>`/`<<`) negli edge specifici s3dgraphy — `extracted_from`, `combines`, `has_property`, `has_documentation`, `has_data_provenance`, `is_part_of` — leggendo le `allowed_connections` dal datamodel, con swap di direzione quando la regola combacia al contrario; il tipo EM viene da `attributes['unita_tipo']`, non dalla classe Python; Combiner/Extractor mai collegati a US/USM. 16 test in `tests/sync/test_paradata_edge_resolver.py`.
- `graph_projector._is_us_node` (+3 call site in `_propagate`/`_enrich`): da test sul prefisso del nome classe (`startswith("Stratigraphic")`) a walk della MRO (sottoclassi di `StratigraphicNode`) → USV/SF/VSF ora indicizzati e i loro `rapporti` diventano edge.

**Test delta**: suite `tests/sync` **415 passed**, zero nuove regressioni.

### English

**EM export: typed paradata edges + connected USV/SF** (branch `Stratigraph_00001`, untagged interim). New `paradata_edge_resolver.py` post-pass over `populate_graph` retypes EM-shorthand `generic_connection` edges into the specific s3dgraphy types (`extracted_from`/`combines`/`has_property`/`has_documentation`/`has_data_provenance`/`is_part_of`) via `allowed_connections`, node EM type from `attributes['unita_tipo']`, direction swap when matched in reverse; Combiner/Extractor never link plain US/USM. Second fix: `_is_us_node` (+3 call sites) now walks the MRO instead of a class-name prefix, so `StructuralVirtualStratigraphicUnit`/`SpecialFindUnit`/`VirtualSpecialFindUnit` get indexed and their rapporti become edges. 16 new resolver tests; suite 415 passed.

---

## [5.12.8-alpha] — 2026-06-08

### Italiano

**Fix schema: `us_table.other_locations` su updater + template** (branch `Stratigraph_00001`, untagged interim).

La colonna `other_locations` (yE-F) era dichiarata nell'ORM (`US_table.py`) ma esisteva solo come migrazione manuale → un DB nato dal template falliva all'apertura con `OperationalError: no such column`.

- `modules/db/sqlite_db_updater.py` (`update_us_table`): aggiunge `other_locations TEXT` via `add_column_if_missing`.
- `modules/db/postgres_db_updater.py`: nuovo `update_us_table()` chiamato in `run_essential_migrations` (eseguito ad ogni connessione).
- Template `resources/dbfiles/pyarchinit.sqlite` e `pyarchinit_db.sqlite` aggiornati: i nuovi DB nascono completi, gli esistenti si auto-riparano alla riconnessione.

### English

**Schema fix: `us_table.other_locations` on updaters + templates** (branch `Stratigraph_00001`, untagged interim). The yE-F column was in the ORM but only existed as a manual migration — absent from the shipped templates and on-open updaters, so template-born DBs errored on open. Added to SQLite `update_us_table` (`add_column_if_missing`), to a new PostgreSQL `update_us_table()` run via `run_essential_migrations` on every connection, and to both shipped sqlite templates. Existing DBs self-heal on reconnect.

---

## [5.12.7-alpha] — 2026-06-08

### Italiano

**s3dgraphy bump 1.6.0.dev8 → 1.6.0.dev9 + stop-gap ritirato** (branch `Stratigraph_00001`, untagged interim).

- `requirements.txt`: pin `s3dgraphy==1.6.0.dev8` → `==1.6.0.dev9`; `ext_libs/s3dgraphy` ri-vendorizzato. dev9 = dev8 + PR #23 mergiato (vocabolario multilingue dei rapporti, 10 relazioni × 10 lingue + `"supports"→is_abutted_by`).
- `modules/s3dgraphy/sync/rapporti.py` ri-sincronizzato **verbatim** da dev9: il blocco vocabolario locale non è più una divergenza; tutti i simboli consumati (`CANONICAL_UNIT_TYPES`, `strip_us_prefix`, `select_rapporti_label`, …) restano esportati.
- **Eliminato** il monkeypatch `modules/s3dgraphy/sync/ext_rapporti_patch.py` e la chiamata in `pyarchinitPlugin.initGui()`: il path d13 risolve il vocabolario nativamente da ext_libs dev9.
- `tests/sync/test_rapporti_multilingual_map.py` resta come guardia anti-drift upstream/i18n.

**Test delta**: suite **399 passed** col core dev9, zero nuove regressioni.

### English

**s3dgraphy bump 1.6.0.dev8 → 1.6.0.dev9 + stop-gap retired** (branch `Stratigraph_00001`, untagged interim). Pin dev8→dev9, ext_libs re-vendored; dev9 includes merged PR #23 (multilingual relationship-label vocabulary). `modules/s3dgraphy/sync/rapporti.py` re-synced verbatim from dev9 (all consumed symbols still exported, no import breaks); **removed** the `ext_rapporti_patch.py` boot monkeypatch and its `initGui()` call — d13 export now resolves the vocab natively from ext_libs. The consistency test stays as a drift guard. Suite 399 passed.

---

## [5.12.6-alpha] — 2026-06-07

### Italiano

**s3dgraphy bump 1.6.0.dev7 → 1.6.0.dev8** (branch `Stratigraph_00001`, untagged interim).

- `requirements.txt`: pin `s3dgraphy==1.6.0.dev7` → `==1.6.0.dev8`; `ext_libs/s3dgraphy` ri-vendorizzato. dev8 = dev7 + PR #22 mergiato (multilingual unita_tipo: `UNITA_TIPO_CANONICAL` dict + `canonical_unita_tipo()` + `_SHORTHAND_TOKENS` + `_source_rapporti_label`), puramente additivo.
- Resta locale in `modules/s3dgraphy/sync/rapporti.py` il vocabolario multilingue dei rapporti (candidato a secondo PR upstream); il monkeypatch `ext_rapporti_patch.py` resta attivo.

**Test delta**: suite **399 passed**; in repo cambia solo il pin (`ext_libs` è git-ignored).

### English

**s3dgraphy bump 1.6.0.dev7 → 1.6.0.dev8** (branch `Stratigraph_00001`, untagged interim). Pin dev7→dev8, ext_libs re-vendored; dev8 = dev7 + merged PR #22 multilingual unita_tipo fix (now official upstream). The multilingual relationship-label vocabulary stays local in `rapporti.py` (second upstream PR candidate); `ext_rapporti_patch.py` stays active. No breaking changes; suite 399 passed; only `requirements.txt` changes in-repo.

---

## [5.12.5-alpha] — 2026-06-07

### Italiano

**Verifica rapporti: dettaglio direzionale di cicli/contraddizioni, localizzato** (branch `Stratigraph_00001`, untagged interim).

Cicli e contraddizioni mostrano ora la catena completa con il rapporto di ogni passo (es. `US 616 «Coperto da» US 618 ⇄ US 618 «Coperto da» US 616`), nella lingua di QGIS.

- `modules/utility/rapporti_check.py`: `check_rapporti(..., lang=...)`; parole dei rapporti dalla tabella i18n `RELATIONSHIPS` (tutte le 10 lingue), prefisso unità localizzato (US/SU/SE/UE/…), template messaggi it/en/de/es/fr/pt (fallback inglese). Nuova `kind_title(kind, lang)` per i titoli di gruppo.
- `gui/rapporti_check_dialog.py`: legge la lingua da `QgsSettings("locale/userLocale")` e la passa alla verifica.

**Test delta**: suite **397 passed** (+`test_contradiction_summary_is_localized_and_directional`, `test_kind_title_localized_with_fallback`).

### English

**Verifica rapporti: directional, localized cycle/contradiction detail** (branch `Stratigraph_00001`, untagged interim). Cycles and contradictions now show the full chain with each step's relationship in the QGIS UI language. `check_rapporti(..., lang=...)`: relationship words from pyArchInit's i18n `RELATIONSHIPS` table (all 10 languages), localized unit prefix, message templates for it/en/de/es/fr/pt (English fallback); new `kind_title(kind, lang)`. The dialog reads `QgsSettings("locale/userLocale")` and passes it through. Suite 397 passed.

---

## [5.12.4-alpha] — 2026-06-07

### Italiano

**Reciprocità rapporti: copertura completa di tutte le 10 lingue pyArchInit** (branch `Stratigraph_00001`, untagged interim).

Completa/corregge [5.12.2-alpha]: il reciproco di "Abuts" è **"Supports"** (indice 9 di `RELATIONSHIPS`) e il fallimento di round-trip valeva per ogni lingua, non solo l'inglese.

- `modules/s3dgraphy/sync/rapporti.py`: rimossi gli alias non canonici; `RAPPORTI_TO_EDGE_TYPE` esteso a **10 relazioni × 10 lingue** (it, en, de, es, fr, ar, ca, ro, pt, el), derivato dalla tabella i18n `RELATIONSHIPS` (duplicata, non importata, per non accoppiare il package sync a `pyarchinit.*`). Da 20 → 97 chiavi.
- NEW `tests/sync/test_rapporti_multilingual_map.py`: la tabella embedded deve combaciare esattamente con `RELATIONSHIPS`; coppie inverse coerenti con `_EDGE_TYPE_INVERSE`.

**Test delta**: suite **397 passed**. Copertura multilingue candidata a PR upstream s3dgraphy.

### English

**Rapporti reciprocity: full coverage of all 10 pyArchInit languages** (branch `Stratigraph_00001`, untagged interim). `parse_rapporti` now recognises relationship labels in all 10 languages, not just it/en — [5.12.2] had patched only English `abuts` with invented aliases. Replaced with the full 10×10 mapping in `RAPPORTI_TO_EDGE_TYPE` (20 → 97 keys), derived from pyArchInit's i18n `RELATIONSHIPS` table (duplicated, not imported); new consistency test `test_rapporti_multilingual_map.py` fails if the duplicate drifts and checks inverse pairs against `_EDGE_TYPE_INVERSE`. Suite 397 passed; upstream PR candidate.

---

## [5.12.3-alpha] — 2026-06-07

### Italiano

**"Verifica rapporti" spostata da menu a tab del dialog di import** (branch `Stratigraph_00001`, untagged interim).

- `gui/rapporti_check_dialog.py`: logica estratta in `RapportiCheckPanel(QWidget)` riutilizzabile, con parametro opzionale `db_provider` (callable → `DbHandle`); `RapportiCheckDialog(QDialog)` resta come thin wrapper.
- `modules/s3dgraphy/s3dgraphy_dot_bridge.py`: nuovo tab **"Verifica rapporti"** in `S3DGraphyExportDialog`; dopo un import riuscito il dialog passa al tab e preseleziona il sito importato.
- `pyarchinitPlugin.py`: rimossi l'azione di menu `actionRapportiCheck` (4 rami `initGui`) e l'handler `runRapportiCheck`.

Cambiamento GUI, nessun test automatico; il core `rapporti_check` è invariato e coperto dai test esistenti.

### English

**"Verifica rapporti" moved from menu to a tab in the import dialog** (branch `Stratigraph_00001`, untagged interim). Logic extracted into a reusable `RapportiCheckPanel(QWidget)` with an optional `db_provider` callable (→ `DbHandle`); `RapportiCheckDialog(QDialog)` stays as a thin wrapper. `s3dgraphy_dot_bridge.py` adds a "Verifica rapporti" tab to `S3DGraphyExportDialog` that auto-activates and pre-selects the site after a successful import. `pyarchinitPlugin.py` drops `actionRapportiCheck` (4 initGui branches) and `runRapportiCheck`. GUI change; the `rapporti_check` core is unchanged.

---

## [5.12.2-alpha] — 2026-06-07

### Italiano

**Fix auto-fix reciprocità: l'inverso di "abuts" ora round-trippa (vocab + guardia onestà)** (branch `Stratigraph_00001`, untagged interim).

Su `test_6` (khutm, etichette inglesi) la verifica dichiarava 113 correzioni ma ne risolveva ~6: `RAPPORTI_TO_EDGE_TYPE` non aveva etichette inglesi per `is_abutted_by`, quindi `parse_rapporti("Supports")` scartava silenziosamente l'inverso calcolato da `get_inverse_relationship("Abuts")`.

- `modules/s3dgraphy/sync/rapporti.py`: aggiunti gli alias inglesi `"supports"`, `"abutted by"`, `"is abutted by"` per `is_abutted_by` (su `test_6`: reciprocità **107 → 0**).
- `modules/utility/rapporti_check.py` — *guardia di onestà*: una reciprocità è auto-correggibile solo se `RAPPORTI_TO_EDGE_TYPE[inv] == _EDGE_TYPE_INVERSE[et]`, altrimenti scelta manuale → il conteggio in anteprima è sempre veritiero.

**Test delta**: suite **394 passed** (+`test_abuts_reciprocity_fix_label_round_trips`, `test_parse_rapporti_knows_english_is_abutted_by`).

### English

**Reciprocity auto-fix: the inverse of "abuts" now round-trips (vocab + honesty guard)** (branch `Stratigraph_00001`, untagged interim). On English-language sites the check claimed 113 fixes but resolved ~6: s3dgraphy's `RAPPORTI_TO_EDGE_TYPE` had no English label for `is_abutted_by`, so `parse_rapporti("Supports")` silently dropped the i18n-derived inverse. Added the missing English aliases in `rapporti.py` (reciprocity 107 → 0 on `test_6`); `rapporti_check.py` gains an honesty guard — a reciprocity is auto-fixable only when the inverse label round-trips to the correct inverse edge type, otherwise it is surfaced as a manual choice. Suite 394 passed.

---

## [5.12.1-alpha] — 2026-06-07

### Italiano

**Fix import round-trip: copia cross-sito invece di spostamento + skip nodi sintetici** (branch `Stratigraph_00001`, untagged interim).

`GraphIngestor.populate_list` abbinava le righe per `node_uuid` senza filtro sito e forzava `sito` al target → importare il GraphML di un sito A in un sito B **spostava** le righe di A (azzerandolo); i nodi `_synth_BR_*` tornavano come finte US.

- `graph_ingestor._resolve_target_row()`: stesso sito → UPDATE in place (round-trip idempotente, AC-2 preservato); cross-sito → **INSERT di una copia con `node_uuid` nuovo (uuid7)**, sorgente intatta; re-import della copia → match per chiave naturale `(sito, area, us, unita_tipo)` → UPDATE idempotente.
- `graph_ingestor._is_synthetic_node()`: nodi `_synth_*` saltati nei loop detection + write.
- `node_uuid` mai riscritto in UPDATE.

**Test delta**: NEW `tests/sync/test_round_trip_file.py`; suite **392 passed**, 2 round-trip ex-`xfail` ora passano.

### English

**Import round-trip fix: cross-site copy instead of move + synthetic-node skip** (branch `Stratigraph_00001`, untagged interim). `GraphIngestor.populate_list` matched rows by `node_uuid` with no sito filter and forced `sito` to the target, so importing site A's GraphML into site B **moved** A's rows (emptying A); `_synth_BR_*` diamonds came back as bogus US rows. New `_resolve_target_row()`: same site → UPDATE in place (AC-2 preserved); cross-site → INSERT a copy with a fresh uuid7 `node_uuid`; copy re-import matches the natural key `(sito, area, us, unita_tipo)` → idempotent UPDATE. `_is_synthetic_node()` skips `_synth_*` in both loops; `node_uuid` is never rewritten on UPDATE. New `test_round_trip_file.py`; suite 392 passed, 2 previously-xfail round-trips now pass.

---

## [5.12.0-alpha] — 2026-06-06

### Italiano

**Verifica rapporti stratigrafici + auto-fix conservativo + import copia** (branch `Stratigraph_00001`, untagged interim).

- NEW `modules/utility/rapporti_check.py` (core Qt-free): costruisce il grafo del sito (`GraphProjector`) ed esegue `detect_stratigraphic_cycles` + `validate_connection` di s3dgraphy + scan di reciprocità — ristretto ai soli nodi US reali (placeholder sintetici esclusi). Fix conservativi: self-loop → rimozione; reciprocità mancante → CREA il rapporto inverso localizzato (`get_inverse_relationship`); contraddizioni/cicli → scelta manuale. `apply_edits` fa snapshot poi scrive via `DbHandle` (SQLite + PostgreSQL); `rollback` ripristina **byte-identico**.
- NEW `gui/rapporti_check_dialog.py` + voce di menu: sito → report ad albero → anteprima diff → Applica / Annulla ultimo fix.
- Import copia (anti-rename): `regenerate_node_uuids(graph)` + flag `--copy` in `scripts/s3dgraphy_sync.py` (path `populate_list`); wiring GUI in sospeso.

**Test delta**: NEW `tests/sync/test_rapporti_check.py` + `test_import_copy_mode.py`; suite **389 passed** / 6 xfailed.

### English

**Stratigraphic rapporti check + conservative auto-fix + import copy** (branch `Stratigraph_00001`, untagged interim). New Qt-free `modules/utility/rapporti_check.py`: builds the site graph via `GraphProjector`, runs s3dgraphy `detect_stratigraphic_cycles` + `validate_connection` + a reciprocity scan restricted to real us_table-backed nodes; conservative fixes (self-loop removal; missing reciprocity → CREATE the localized inverse rapporto; contradictions/cycles surfaced for manual choice); `apply_edits` snapshots then writes via `DbHandle`, `rollback` restores byte-identical. New `gui/rapporti_check_dialog.py` + menu action. Import-copy helper: `regenerate_node_uuids(graph)` + `--copy` flag in `scripts/s3dgraphy_sync.py` (GUI wiring pending). New tests; suite 389 passed / 6 xfailed.

---

## [5.11.4-alpha] — 2026-06-06

### Italiano

**DB update: coercion `''` → NULL per colonne numeriche (PG strict-typing)** (branch `Stratigraph_00001`, untagged interim).

La scheda Periodizzazione in UPDATE crashava su PostgreSQL con `InvalidTextRepresentation: invalid input syntax for type bigint: "" ... cont_per=''`: il form passa `''` per i line-edit vuoti, PG lo rifiuta per colonne `Integer`/`bigint` (SQLite type-loose lo tollera). Nessun drift di schema; il path INSERT già coerceva, mancava l'UPDATE centrale.

- `modules/db/pyarchinit_db_manager.py`: nuovo `_coerce_numeric_blanks(params, table_class_name)` — companion in scrittura di `_normalize_query_params` — chiamato in `update()`: `''`/spazi → `None` per colonne con `python_type` int/float; colonne testuali e valori valorizzati invariati. Vale per tutte le schede su PostgreSQL, no-op su SQLite.

Nota: `cont_per` resta NULL dopo import GraphML — ricalcolare con `update_cont_per` se serve.

### English

**DB update: `''` → NULL coercion for numeric columns (PG strict-typing)** (branch `Stratigraph_00001`, untagged interim). The central UPDATE path crashed on PostgreSQL when a form handed `''` for an untouched numeric line-edit (`InvalidTextRepresentation` on `cont_per`); no schema drift — the ORM declares `Integer` correctly. New `_coerce_numeric_blanks(params, table_class_name)` in `modules/db/pyarchinit_db_manager.py` (write-path companion of `_normalize_query_params`, called inside `update()`) converts `''`/whitespace to `None` for columns whose SQLAlchemy `python_type` is int/float. Generic across all forms' UPDATE on PostgreSQL; no-op on SQLite.

---

## [5.11.3-alpha] — 2026-06-06

### Italiano

**Import: epoch INSERT robusto al desync di sequence PostgreSQL** (branch `Stratigraph_00001`, untagged interim).

L'import in un sito target nuovo (anche in anteprima dry-run) crashava con `UniqueViolation ... periodizzazione_table_pkey`: le sequence serial del DB PG erano rimaste indietro rispetto ai dati (tipico post-`pg_restore`).

- `modules/s3dgraphy/sync/graph_ingestor.py`: nuovo `_resync_pg_serial_sequences(conn, handle)` chiamato all'apertura della transazione di `populate_list` → `setval` delle sequence di `us_table.id_us` e `periodizzazione_table.id_perfas` a `MAX(pk)` prima di scrivere. Solo PostgreSQL, no-op su SQLite. Ogni `setval` gira in un proprio `SAVEPOINT` (`begin_nested`) così una tabella/colonna assente non aborta la transazione d'ingest.

**Test delta**: `test_graph_ingestor.py::test_resync_pg_serial_sequences_is_noop_on_sqlite`; suite **380 passed** / 6 xfailed.

### English

**Import: epoch INSERT robust to desynced PostgreSQL sequences** (branch `Stratigraph_00001`, untagged interim). Importing into a new target site (even in dry-run preview) raised `UniqueViolation` on `periodizzazione_table_pkey` because the PG serial sequences lagged the data (typical after `pg_restore`). New `_resync_pg_serial_sequences(conn, handle)` in `graph_ingestor.py`, called at the start of `populate_list`'s transaction, `setval`s `us_table.id_us` + `periodizzazione_table.id_perfas` to `MAX(pk)` before writing; PostgreSQL-only, no-op on SQLite; each `setval` runs in its own `SAVEPOINT` (`begin_nested`) so a missing table can't abort the ingest. Test added; suite 380 passed / 6 xfailed.

---

## [5.11.2-alpha] — 2026-06-06

### Italiano

**GraphProjector: riconoscimento US/USM multilingua (export DB non italiani)** (branch `Stratigraph_00001`, untagged interim).

Il gating stratigrafico in `graph_projector.py` usava una tupla solo italiana (`"US","USM","USD","USV",…`): su un DB inglese (khutm: 479/485 righe `SU`/`WSU`) `populate_graph` produceva 6 nodi-us / 0 strat-edge.

- `modules/s3dgraphy/sync/graph_projector.py`: nuova mappa `_UNITA_TIPO_CANONICAL` + `_canonical_unita_tipo()`; gating e factory `_create_stratigraphic_node_for_unita_tipo` usano il codice canonico (`ut_canon`), mentre `attributes['unita_tipo']` conserva l'originale (round-trip + dispatch rapporti language-aware).

Dopo il fix, sul vero Al-Khutm: **485 nodi-us / 2368 strat-edge**, d13 tutto in inglese; sistemata anche la copertura del raggruppamento per area. **Test delta**: `test_graph_projector.py::test_projector_recognizes_localized_su_wsu`; suite **379 passed** / 6 xfailed.

### English

**GraphProjector: multilingual US/USM recognition (non-Italian DB export)** (branch `Stratigraph_00001`, untagged interim). The stratigraphic gating used an Italian-only tuple, so on an English DB (479/485 rows `SU`/`WSU`) `populate_graph` produced 6 us-nodes / 0 strat-edges. New `_UNITA_TIPO_CANONICAL` map + `_canonical_unita_tipo()` in `graph_projector.py`: gating and the `_create_stratigraphic_node_for_unita_tipo` factory use the canonical code while `attributes['unita_tipo']` keeps the original (round-trip + language-aware rapporti dispatch). After the fix on real Al-Khutm: 485 us-nodes / 2368 strat-edges, d13 all English; area-grouping coverage fixed too. Suite 379 passed / 6 xfailed.

---

## [5.11.1-alpha] — 2026-06-06

### Italiano

**d13 physical_relationships: US/USM multilingua + etichette localizzate** (branch `Stratigraph_00001`, untagged interim).

Il dispatch verbose/shorthand di `rapporti.py` riconosceva come canonici solo `{"US","USM"}`: su DB inglesi (`SU`/`WSU`) gli US/USM reali cadevano nello shorthand `>>`/`<<` nel d13.

- `modules/s3dgraphy/sync/rapporti.py`: `CANONICAL_UNIT_TYPES` esteso multilingua (US, USM, SU, WSU, SE, MSE, UE, UEM, USZ, ΣΜ, ΤΣΜ, da `UNIT_TYPE_ABBREV`); `serialize_rapporti_from_edges` preferisce l'etichetta originale del campo `rapporti` del nodo sorgente, capitalizzata (`Covers`/`Copre`/…), con fallback al canonico; le unità virtuali restano `>>`/`<<`, la continuità `>`/`<`.
- NEW `modules/s3dgraphy/sync/ext_rapporti_patch.py` (`apply()` in `pyarchinitPlugin.initGui`): monkeypatch al boot che ricopia i simboli corretti su `ext_libs/s3dgraphy/sync/rapporti.py` (git-ignored, re-installato da PyPI); da rimuovere quando il fix sarà upstream.

**Test delta**: NEW `tests/sync/test_rapporti_multilingual_d13.py` (16 casi); suite **378 passed** / 6 xfailed.

### English

**d13 physical_relationships: multilingual US/USM + localized labels** (branch `Stratigraph_00001`, untagged interim). The verbose/shorthand dispatch in `rapporti.py` only treated Italian `{"US","USM"}` as canonical, so English `SU`/`WSU` rows fell to the `>>`/`<<` shorthand in d13. `CANONICAL_UNIT_TYPES` extended multilingual (from `UNIT_TYPE_ABBREV`); `serialize_rapporti_from_edges` prefers the source node's own `rapporti` label, capitalized, falling back to the canonical one; virtual units keep `>>`/`<<`, continuity `>`/`<`. New boot monkeypatch `ext_rapporti_patch.py` (`apply()` in `initGui`) copies the corrected symbols onto the git-ignored ext_libs module — to be removed once fixed upstream. 16 new tests; suite 378 passed / 6 xfailed.

---

## [5.11.0-alpha] — 2026-06-06

### Italiano

**Allineamento a s3dgraphy 1.6.0.dev7 (Phase 1)** (branch `Stratigraph_00001`, untagged interim; lavoro svolto sul branch `s3dgraphy-1.6-migration`).

- `requirements.txt`: pin `s3dgraphy>=1.5.0` → `==1.6.0.dev7`; `ext_libs/s3dgraphy` 1.5.0 → dev7 (`pip install --target ext_libs --no-deps --pre`; include **d13** in `exporter/graphml/*` + `importer/import_graphml.py`).
- `modules/s3dgraphy/sync/` (import path `modules.s3dgraphy.sync.*` invariato → zero churn ai call-site): **ADD** `rapporti.py` (`parse_rapporti` / `serialize_rapporti_from_edges`); **UPDATE** `graph_ingestor.py`, `graph_projector.py`, `graphml_writer.py` alle versioni dev7 canonical-edges; `__init__.py` merge 3-way con innesto di `get_vocab_provider()`; **preservati** `vocab_provider.py`, `_workspace.py`, `edge_registry.py`, `pyarchinit_pg_importer.py`.
- `tests/sync/`: baseline AC-2 `mini_volterra_baseline_ai03.graphml` rinfrescato all'output canonical-edges+d13 (equivalenza verificata); 6 test marcati `xfail` (debito upstream, in attesa s3Dgraphy #13).

**Verifica zero regressioni**: BEFORE (1.5.0) 9 failed / 368 passed / 9 errors → AFTER (dev7) 9 failed / 362 passed / 6 xfailed / 9 errors; i residui sono tutti `test_*_pg.py` pre-esistenti, **0 fallimenti non-PG**.

### English

**Alignment to s3dgraphy 1.6.0.dev7 (Phase 1)** (branch `Stratigraph_00001`, untagged interim; work done on `s3dgraphy-1.6-migration`). Pin `s3dgraphy>=1.5.0` → `==1.6.0.dev7`; ext_libs re-vendored (includes d13). Vendored sync tree updated with zero call-site churn: ADD `rapporti.py` (`parse_rapporti`/`serialize_rapporti_from_edges`), UPDATE `graph_ingestor.py`/`graph_projector.py`/`graphml_writer.py` to dev7 canonical-edges, `__init__.py` 3-way merge grafting `get_vocab_provider()`; preserved `vocab_provider.py`, `_workspace.py`, `edge_registry.py`, `pyarchinit_pg_importer.py`. AC-2 baseline `mini_volterra_baseline_ai03.graphml` refreshed to the canonical-edges+d13 output; 6 tests marked xfail (upstream test debt). Before/after proof: 368 → 362 passed / 6 xfailed, residual failures all pre-existing `test_*_pg.py`, 0 non-PG failures.

---

## [5.10.1-alpha] — 2026-05-24

### Italiano

**US-USM rapporti save: consistenza posizionale delle celle vuote** (branch `Stratigraph_00001`, untagged interim).

In `tableWidget_rapporti` (4 colonne) e `tableWidget_rapporti2` (7 colonne), `table2dict` saltava le celle mai toccate (`item(r,c)` → `None`) invece di salvare `""` → sottoliste a lunghezza variabile nel campo `rapporti`, fino al caso corrotto posizionalmente (`['Coperto da', '7', 'Roma']` con il sito in posizione area).

- `tabs/US_USM.py`: `table2dict()` nuovo parametro opt-in `preserve_empty: bool = False`; con `True` le celle `None` diventano `""`. Attivato solo ai call site rapporti in `insert_new_rec()` e `set_LIST_REC_TEMP()`; gli altri tableWidget mantengono il comportamento skip-None.
- Chiude il "Fix C" residuo della serie di master (Fix A `get_all_areas` e Fix B `_update_rapporti_add_area_sito`/`_update_rapporti2_add_area_sito` erano già su questo branch). Nessuna migrazione: le sottoliste corte si riparano col prossimo `update_all_areas` (`Ctrl+U`).

### English

**US-USM rapporti save: positional consistency for empty cells** (branch `Stratigraph_00001`, untagged interim). `table2dict` skipped untouched cells (`item(r,c)` returns `None`) instead of saving `""`, producing length-variable — and in the worst case positionally corrupted — sublists in the `rapporti` field. Added an opt-in `preserve_empty: bool = False` parameter to `table2dict()` in `tabs/US_USM.py`, enabled only at the rapporti call sites in `insert_new_rec()` and `set_LIST_REC_TEMP()`; all other tableWidgets keep the skip-None default. Closes the residual "Fix C" (Fixes A/B were already on this branch via Phase 2); no migration needed — short sublists are repaired by the next `update_all_areas` run.

---

## [5.10.0-alpha] — 2026-05-22

### Italiano

**Extended Matrix renderer (Graphviz dot + EM palette icons)** (pyarchinit tag `5.10.0-alpha`, 11 commit `7cf297fd..5d990988`).

Dopo `pushButton_export_extended_matrix`, il plugin genera automaticamente un `<base>_swimlane.png` usando Graphviz `dot` come layout engine (equivalente batch di "Apply Swimlane Layout + Orthogonal Edges" in yEd).

- 5 nuovi moduli (~1900 righe) in `modules/utility/`: `em_palette_parser.py`, `s3d_json_loader.py`, `harris_swimlane_layout.py`, `matrix_swimlane_renderer.py` (fallback matplotlib), `extended_matrix_renderer.py` (**principale**, dot-based con EM palette icons ufficiali da s3dgraphy).
- Layout `dot` (`splines=ortho`, `rankdir=TB`, `compound=true`, `pack=true`); edge tipizzati dal campo `pyarchinit.rapporti` (solid navy / dashed rosso per Taglia / doppia linea nera `{rank=same}` per Uguale a / dashed grigio per `<<`/`>>`); dedup archi reciproci via `frozenset((src,tgt))` (204→118 su test_1); output 300 dpi A3; key lookup dinamico via `<key attr.name>`.
- Wire in `modules/s3dgraphy/s3dgraphy_dot_bridge.py:export_extended_matrix_multi_format`: try `extended_matrix_renderer` → fallback `matrix_swimlane_renderer`; salva `<base>_swimlane.png` + `.dot`.
- Dipendenza esterna: binario Graphviz `dot` (auto-discovery `shutil.which("dot")` + path fallback); se assente → fallback matplotlib automatico.

Validato su `test_1.graphml` (83 nodi, 118 edge dedup, 7 cluster): PNG 1.1 MB @ 300 dpi, 66/83 paradata con EM icons.

### English

**Extended Matrix renderer (Graphviz dot + EM palette icons)** (pyarchinit tag `5.10.0-alpha`, 11 commits `7cf297fd..5d990988`). After `pushButton_export_extended_matrix` the plugin automatically generates `<base>_swimlane.png` using Graphviz `dot` as the layout engine. 5 new modules (~1900 lines) in `modules/utility/` — `em_palette_parser.py`, `s3d_json_loader.py`, `harris_swimlane_layout.py`, `matrix_swimlane_renderer.py` (matplotlib fallback), `extended_matrix_renderer.py` (primary, dot-based with official EM palette icons). Typed edges from the `pyarchinit.rapporti` field, reciprocal-edge dedup via `frozenset((src,tgt))` (204→118), 300 dpi A3 output, dynamic `<key attr.name>` lookup. Wired in `s3dgraphy_dot_bridge.py:export_extended_matrix_multi_format` (dot → matplotlib fallback; saves `<base>_swimlane.png` + `.dot`). Requires the Graphviz `dot` binary (auto-discovery via `shutil.which` + fallback paths; graceful matplotlib fallback if missing). Validated on `test_1.graphml`: 83 nodes, 118 deduped edges, 66/83 paradata nodes with EM icons.

---

## [yed-f-fix-duplicate-primary] — 2026-05-16

### Italiano

**Hotfix yE-F duplicate-primary** (pyarchinit tag `yed-f-fix-duplicate-primary-5.9.0.1-alpha`, commit `1653363c` + 1 follow-up PG conftest). Predecessore: `yed-f-multifolder-5.9.0-alpha`.

**Bug**: su import yEd graphml reali con paradata multi-folder (es. `DOC.01` referenced da 5 folders `VA01..VA05`), il primary `attivita` veniva sovrascritto dall'ULTIMO folder iterato, e il valore primary risultava duplicato dentro `other_locations`.

**Root cause**: `_apply_yed_folder_dimensions` (`modules/s3dgraphy/sync/yed_import_pipeline.py:911-995`) itera ogni folder ed esegue `UPDATE us_table SET <dim>=<value> WHERE node_uuid IN (...)`. Per le row paradata fold (N occorrenze yEd → 1 us_table row → 1 node_uuid condiviso), ogni `UPDATE` per-folder colpisce la stessa row; vince l'ultima iterazione.

**Fix**: quando `dim == "attivita"`, filtra fuori i node_uuid paradata dall'`UPDATE` di `_apply_yed_folder_dimensions` — yE-F ha già scritto il primary corretto (primo folder in document order) durante l'INSERT fold in `_write_us_rows`. Il SELECT pre-filtro usa `unita_tipo IN ('DOC','Combinar','Extractor','property')` per identificare le row paradata.

**Simboli modificati**:

- `modules/s3dgraphy/sync/yed_import_pipeline.py`:
  - NEW `_PARADATA_NODEDUP_UTS: frozenset[str]` promosso a module-level (era local in `_write_us_rows`).
  - `_apply_yed_folder_dimensions(conn, folders, sito, uuid_map)` — aggiunto paradata-skip pre-filtro per `dim == "attivita"` (12 nuove righe, ~966-978).
- `tests/sync/test_yef_fold.py`:
  - NEW test `test_apply_yed_folder_dimensions_skips_paradata_attivita` — regression: attivita resta sul primo folder document-order e non duplicata in other_locations.
- `tests/sync/conftest_pg.py`:
  - PG `us_table` DDL esteso con colonna `other_locations TEXT` per parità PG-online con SQLite.

**Test delta**: 351 → **352 sync test passed** / 35 skipped (PG offline) / 0 failed.

**PG portability**: fix puro SQL portabile — `text()` + named bind params, nessuna sintassi PG-specific o SQLite-specific. Funziona su entrambi i backend. DDL conftest PG aggiornato per copertura PG-online completa.

**AC-2 byte-identical baseline**: preservato (resolver attiva solo quando il fan-out è stato eseguito; questo fix tocca solo l'`UPDATE` path import-time).

### English

**yE-F duplicate-primary hotfix** (pyarchinit tag `yed-f-fix-duplicate-primary-5.9.0.1-alpha`, commit `1653363c` + 1 follow-up PG conftest update). Predecessor: `yed-f-multifolder-5.9.0-alpha`.

**Bug**: on real yEd graphml imports with multi-folder paradata (e.g. `DOC.01` appearing in 5 folders `VA01..VA05`), the primary `attivita` was overwritten by the LAST iterated folder, and the primary value was duplicated inside `other_locations`.

**Root cause**: `_apply_yed_folder_dimensions` (`modules/s3dgraphy/sync/yed_import_pipeline.py:911-995`) iterates every folder and runs `UPDATE us_table SET <dim>=<value> WHERE node_uuid IN (...)`. For paradata fold rows (N yEd occurrences → 1 us_table row → 1 shared node_uuid), every folder's `UPDATE` hits the same row; the last iteration wins.

**Fix**: when `dim == "attivita"`, filter out paradata node_uuids from the `_apply_yed_folder_dimensions` `UPDATE` — yE-F has already written the correct primary (first folder in document order) during the `_write_us_rows` fold INSERT. The new SELECT pre-filter uses `unita_tipo IN ('DOC','Combinar','Extractor','property')` to identify paradata rows.

**Symbols changed**:

- `modules/s3dgraphy/sync/yed_import_pipeline.py`:
  - NEW `_PARADATA_NODEDUP_UTS: frozenset[str]` promoted to module-level (was a local in `_write_us_rows`).
  - `_apply_yed_folder_dimensions(conn, folders, sito, uuid_map)` — added paradata-skip pre-filter for `dim == "attivita"` (12 new lines, ~966-978).
- `tests/sync/test_yef_fold.py`:
  - NEW test `test_apply_yed_folder_dimensions_skips_paradata_attivita` — regression: attivita stays at first-document-order folder and is not duplicated in other_locations.
- `tests/sync/conftest_pg.py`:
  - PG `us_table` DDL extended with `other_locations TEXT` column for PG-online parity with SQLite.

**Test delta**: 351 → **352 sync tests passed** / 35 skipped (PG offline) / 0 failed.

**PG portability**: fix is pure portable SQL — `text()` + named bind params, no PG-specific or SQLite-specific syntax. Works on both backends. PG conftest DDL updated for full PG-online coverage.

**AC-2 byte-identical baseline**: preserved (resolver only activates when fan-out has run; this fix only touches the import-time `UPDATE` path).

---

## [yed-f-multifolder] — 2026-05-16

### Italiano

**yE-F multi-folder paradata** (pyarchinit tag `yed-f-multifolder-5.9.0-alpha`, commit `83d82f40` su `Stratigraph_00001`). Recupero dell'identity-dedup per i tipi paradata persa in `yed-fastfix-5.8.5-alpha` (Bug R), via single us_table row + colonna `other_locations` (JSON list) + render-time fan-out N copie visive nel graphml ri-esportato. Suite pyarchinit 312 → **351 passed / 35 skipped / 0 failed** (+39 regression test). AC-2 byte-identical preservato (3 AC-2 test ancora verdi).

**Design pattern (fold ↔ fan-out)**:

- **Import (fold)**: cross-folder occurrences di un paradata label (`material`, `D.01`, `position` referenced da folder A + folder B + folder C) sono collassate in **1 sola** us_table row. Colonna `other_locations` (Text JSON) memorizza la lista dei folder secondari oltre al primary (`attivita`). Idempotency con 2-tier degradation: `paradata_primary_by_label` lookup, fallback su DB pre-migration senza `other_locations`.
- **Export (fan-out)**: `_apply_yef_fan_out(graph)` emette **N copie visive** della stessa row paradata (una per ogni folder in primary ∪ other_locations), clonando il node con `_clone_node_for_location()` e stashing `_yef_copies_by_canonical` su graph. Il graphml ri-esportato preserva la presenza cross-folder originale yEd.
- **Edge resolver per-folder**: `_resolve_target_for_folder(target_canonical_node, source_folder, graph)` in `graph_projector._enrich_into` rapporti loop. Risolve il target edge al cloned node giusto in base al folder sorgente, BEFORE family-preference fallback. AC-2 byte-identical preserved quando il graph non ha `_yef_copies_by_canonical` (path legacy).

**Tag rilasciato:**

| Milestone | Tag | Commit |
|---|---|---|
| yE-F Multi-folder paradata | `yed-f-multifolder-5.9.0-alpha` | `83d82f40` |

**Nuovi simboli pubblici (yE-F):**

In `modules/s3dgraphy/sync/yed_import_pipeline.py`:

| Simbolo | Ruolo |
|---|---|
| `_resolve_folder_for_leaf(yed_id, folders) -> str \| None` | Helper module-level: dato un `yed_id` di leaf e la lista di `FolderCandidate`, ritorna il folder dimension value associato (o `None` se non in folder). |

`_write_us_rows` modificato:
- Sostituito branch `_PARADATA_NODEDUP_UTS` no-dedup (Bug R) con yE-F fold (1 row per unique paradata label + `other_locations` JSON).
- Pre-load loop esteso per caricare `paradata_primary_by_label` ai fini idempotency su re-import, con 2-tier degradation per DB non-migrati.

In `modules/s3dgraphy/sync/graphml_writer.py`:

| Simbolo | Ruolo |
|---|---|
| `_clone_node_for_location(primary_node, location, idx, canonical_uuid) -> StratigraphicUnit` | Clona un node primary in una copia visiva per la location specifica; preserva `canonical_uuid` per traceability. |
| `_apply_yef_fan_out(graph) -> int` | Orchestrator: emette N copie visive per ogni multi-folder paradata row, stash `_yef_copies_by_canonical` su graph, ritorna count copie create. |

`export_graphml` modificato: chiama `_apply_yef_fan_out(graph)` tra `populate_graph` e `_filter_by_site`.

In `modules/s3dgraphy/sync/graph_projector.py`:

| Simbolo | Ruolo |
|---|---|
| `_resolve_target_for_folder(target_canonical_node, source_folder, graph)` | Edge resolver per-folder: data una source folder e un target canonical node, ritorna il cloned node corretto (o il canonical se non yE-F). |

`_enrich_into` rapporti loop modificato: chiama `_resolve_target_for_folder` BEFORE family-preference fallback; preserva AC-2 byte-identical quando il graph non ha `_yef_copies_by_canonical`.

In `modules/db/structures/US_table.py`:

| Cambio | Tag |
|---|---|
| Aggiunto `Column('other_locations', Text)` alla us_table declaration | `yed-f-multifolder-5.9.0-alpha` |

In `scripts/migrations/` (NUOVO):

| File | Ruolo |
|---|---|
| `_2026_05_yef_other_locations_lib.py` | `add_other_locations_column(handle) -> int` — idempotent ALTER TABLE ADD COLUMN. Supporta SQLite + PG via DbHandle. |
| `2026_05_yef_other_locations.py` | CLI argparse con `--apply`/`--dry-run` + `--db`/`--conn-str` mutex (pattern PG-A). |

In `pyarchinitPlugin.py`:

| Simbolo | Ruolo |
|---|---|
| QAction "Migrazioni → Aggiungi colonna other_locations (yE-F)" | Menu entry per migration GUI. |
| `_run_yef_migration(self)` | Handler: file picker + confirm dialog + auto-backup + chiamata `add_other_locations_column` + result dialog. |

In `tabs/US_USM.py`:

| Simbolo | Ruolo |
|---|---|
| `_populate_other_locations_logic(widget, db_rows, current_ol_json)` | Module-level: popola `listWidget_other_locations` da DISTINCT attivita query + selectiona items in current_ol_json. |
| `_save_other_locations_logic(widget, current_attivita) -> str \| None` | Module-level: raccoglie selezioni dal widget, esclude current_attivita (sta nel primary `attivita` field), serializza in JSON. |
| `_yef_widget_visible_for_unita_tipo(unita_tipo) -> bool` | Predicate: ritorna `True` per `unita_tipo ∈ _YEF_PARADATA_UTS`. |
| `_YEF_PARADATA_UTS` (frozenset) | Set dei 4 unita_tipo paradata (`DOC`, `Combinar`, `Extractor`, `property`). |

`fill_fields` modificato: popola `listWidget_other_locations` da DISTINCT attivita query + setta visibility iniziale per `unita_tipo`.
`change_label` (slot per `comboBox_unita_tipo`) modificato: toggla widget visibility ad ogni cambio di `unita_tipo`.
`update_record` modificato: side-channel UPDATE su `other_locations` column dopo il main `DB_MANAGER.update`.

In `gui/ui/US_USM.ui`:

| Widget | Ruolo |
|---|---|
| `label_other_locations` (QLabel) | Label visibile sopra il list widget (visible solo per paradata UT). |
| `listWidget_other_locations` (QListWidget) | MultiSelection mode, maxHeight 120px, in tab_2 gridLayout_15. |

In `modules/utility/pyarchinit_i18n_stratigraphic.py`:

| Simbolo | Ruolo |
|---|---|
| `_OTHER_LOCATIONS_LABEL` (dict, 10 langs) | Traduzioni label per `it/en/de/es/fr/ar/ca/ro/pt/el`. |
| `get_other_locations_label(lang)` | Getter con fallback su `en`. |

**Test delta**: 312 → 351 (+39 test). Nuovi file di test:

| File | Tests | Coverage |
|---|---|---|
| `test_yef_fold.py` | 6 | Fold cross-folder occurrences → 1 row + other_locations JSON |
| `test_yef_fanout.py` | 4 | Fan-out N visual copies in export graphml |
| `test_yef_edge_resolver.py` | 3 | Per-folder edge target resolution + AC-2 preservation no-yE-F path |
| `test_yef_ui_widget.py` | 4 | Widget visibility toggle + save/load logic |
| `test_yef_roundtrip.py` | 1 | End-to-end yEd import → DB → graphml export round-trip |
| `test_yef_migration.py` | 4 | Migration idempotency + dry-run + SQLite + PG via fixtures |

Più 1 test rinamato in `test_yed_import_pipeline.py` + DDL fixture updates. 0 regression, AC-2 byte-identical preservato.

**Predecessore**: `[yed-fastfix]` (2026-05-16, commit `a5e8502b`). Il fastfix 19 bug aveva scelto multi-folder visibility scartando identity-dedup; yE-F le riconcilia entrambe via fold-on-import + fan-out-on-export.

### English

**yE-F multi-folder paradata** (pyarchinit tag `yed-f-multifolder-5.9.0-alpha`, commit `83d82f40` on `Stratigraph_00001`). Recovers the identity-dedup for paradata kinds lost in `yed-fastfix-5.8.5-alpha` (Bug R), via single us_table row + `other_locations` (Text JSON list) column + render-time fan-out of N visual copies in the re-exported graphml. pyarchinit suite 312 → **351 passed / 35 skipped / 0 failed** (+39 regression tests). AC-2 byte-identical preserved (3 AC-2 tests still green).

**Design pattern (fold ↔ fan-out)**:

- **Import (fold)**: cross-folder occurrences of a paradata label (`material`, `D.01`, `position` referenced from folder A + folder B + folder C) are collapsed into **a single** us_table row. The `other_locations` column (Text JSON) stores the list of secondary folders beyond the primary (`attivita`). Idempotency with 2-tier degradation: `paradata_primary_by_label` lookup, fallback for pre-migration DBs lacking `other_locations`.
- **Export (fan-out)**: `_apply_yef_fan_out(graph)` emits **N visual copies** of the same paradata row (one per folder in primary ∪ other_locations), cloning the node via `_clone_node_for_location()` and stashing `_yef_copies_by_canonical` on the graph. The re-exported graphml preserves the original yEd cross-folder presence.
- **Per-folder edge resolver**: `_resolve_target_for_folder(target_canonical_node, source_folder, graph)` in `graph_projector._enrich_into` rapporti loop. Resolves the edge target to the correct cloned node based on source folder, BEFORE family-preference fallback. AC-2 byte-identical preserved when the graph has no `_yef_copies_by_canonical` (legacy path).

**Tag shipped:**

| Milestone | Tag | Commit |
|---|---|---|
| yE-F Multi-folder paradata | `yed-f-multifolder-5.9.0-alpha` | `83d82f40` |

**Public symbols added (yE-F)** (see Italian tables above for full descriptions):

- `modules/s3dgraphy/sync/yed_import_pipeline.py`: `_resolve_folder_for_leaf(yed_id, folders) -> str | None` module-level helper. `_write_us_rows` modified: Bug R no-dedup branch replaced with yE-F fold (1 row per unique label + `other_locations` JSON) + pre-load `paradata_primary_by_label` with 2-tier degradation.
- `modules/s3dgraphy/sync/graphml_writer.py`: `_clone_node_for_location(primary_node, location, idx, canonical_uuid) -> StratigraphicUnit` + `_apply_yef_fan_out(graph) -> int` orchestrator. `export_graphml` calls fan-out between `populate_graph` and `_filter_by_site`.
- `modules/s3dgraphy/sync/graph_projector.py`: `_resolve_target_for_folder(target_canonical_node, source_folder, graph)` per-folder edge resolver. `_enrich_into` rapporti loop modified to call it BEFORE family-preference fallback (AC-2 byte-identical preserved when no `_yef_copies_by_canonical`).
- `modules/db/structures/US_table.py`: `Column('other_locations', Text)` added to us_table declaration.
- `scripts/migrations/_2026_05_yef_other_locations_lib.py` (NEW): `add_other_locations_column(handle) -> int` idempotent ALTER TABLE ADD COLUMN (SQLite + PG via DbHandle).
- `scripts/migrations/2026_05_yef_other_locations.py` (NEW): argparse CLI with `--apply`/`--dry-run` + `--db`/`--conn-str` mutex (PG-A pattern).
- `pyarchinitPlugin.py`: new menu QAction "Migrazioni → Aggiungi colonna other_locations (yE-F)" + handler `_run_yef_migration` (file picker + confirm + auto-backup + result dialog).
- `tabs/US_USM.py`: `_populate_other_locations_logic`, `_save_other_locations_logic`, `_yef_widget_visible_for_unita_tipo`, `_YEF_PARADATA_UTS` frozenset (4 paradata UTs: `DOC`, `Combinar`, `Extractor`, `property`). `fill_fields` / `change_label` / `update_record` modified accordingly.
- `gui/ui/US_USM.ui`: new `label_other_locations` (QLabel) + `listWidget_other_locations` (QListWidget, MultiSelection, maxHeight 120px) in `tab_2` `gridLayout_15`.
- `modules/utility/pyarchinit_i18n_stratigraphic.py`: `_OTHER_LOCATIONS_LABEL` dict (10 langs) + `get_other_locations_label(lang)` getter with `en` fallback.

**Test delta**: 312 → 351 (+39 tests) across 6 new test files (`test_yef_fold.py` 6, `test_yef_fanout.py` 4, `test_yef_edge_resolver.py` 3, `test_yef_ui_widget.py` 4, `test_yef_roundtrip.py` 1, `test_yef_migration.py` 4) + 1 renamed in `test_yed_import_pipeline.py` + DDL fixture updates. 0 regressions, AC-2 byte-identical preserved.

**Predecessor**: `[yed-fastfix]` (2026-05-16, commit `a5e8502b`). The 19-bug fastfix had chosen multi-folder visibility over identity-dedup; yE-F reconciles both via fold-on-import + fan-out-on-export.

---

## [yed-fastfix] — 2026-05-16

### Italiano

**Hotfix progressivi yE-D batch A→T** (pyarchinit tag `yed-fastfix-5.8.5-alpha`, commit `a5e8502b` su `Stratigraph_00001`). 19 bug emergi durante manual test su `pyarchinit_test{002..010}.sqlite` — single commit cumulativo dopo iterazioni `cartella senza nome 7→14`. Suite pyarchinit 311 → 354 → **329 dopo refactor** (+18 regression test). AC-2 byte-identical preservato.

**Trade-off principale (Bug R)**: multi-folder visibility > identity-dedup per i tipi paradata. `material`, `D.01`, `position` referenced cross-folder ora producono N us_table rows (una per occurrence yEd, con `us` suffisso `_2`/`_3`, e `d_stratigrafica` = label originale) — restaurato il visual fan-out in yEd ri-esportato. Identity-dedup di varianti tipo `D.001` / `D.001-2` / `D.001bis` collassanti perso; recupero futuro via yE-F design (single row + `other_locations` + render-time fan-out).

**Tag rilasciato:**

| Milestone | Tag | Commit |
|---|---|---|
| yE-D Fastfix batch A→T | `yed-fastfix-5.8.5-alpha` | `a5e8502b` |

(Versioning: `5.8.4-alpha` riservato a dry-run interno tra Bug E e Bug R; rilascio pubblico salta a `5.8.5-alpha`.)

**19 bug fixed** (raggruppati per modulo):

In `modules/s3dgraphy/sync/yed_import_pipeline.py`:

| ID | Sintesi |
|---|---|
| **A** | `_write_rapporti`: rapporti tuple format corretto `[type, us_target, area, sito]` (posizioni 1 e 3 erano invertite, reader pyarchinit non risolveva mai i target). |
| **B** | `_write_us_rows`: nuovo arg `member_to_period`; `periodo_iniziale`/`fase_iniziale` propagati su us_table dalla `PeriodCandidate.member_yed_ids` parsata. `period_finale`/`fase_finale` settati pari (MVP single-period US). |
| **C** | `_write_periodizzazione_rows`: aggiunta colonna `cont_per` (UI "Codice periodo") all'INSERT con valore = `periodo_i` sequenza. |
| **E** | `_strip_unita_tipo_prefix(label, unita_tipo)` helper: `us_table.us` stripped del prefisso (`US100` → `'100'`, `USV200` → `'200'`, `USVs5` → `'5'`). SF/VSF/RSF aggiunti a `_SQL_US_KINDS` (was inventario-only); `_DUAL_WRITE_INV_KINDS = {SF, VSF, RSF}` nuovo set per dual-write us_table + inventario_materiali. |
| **F** | Token rapporti via `_select_rapporti_label(edge_type, src_ut, tgt_ut)` (riusato da `graph_ingestor`): verbose IT (`Copre`/`Coperto da`/`Taglia`/...) per US-USM-USM, `>>`/`<<` per altri non-canonici, `>`/`<` per Continuity. |
| **G** | `_PARADATA_KINDS = frozenset()` empty; DOC/Combinar/Extractor/property → us_table records con `unita_tipo='DOC'`/`'Combinar'`/`'Extractor'`/`'property'` (convenzione pyarchinit verificata su `pyarchinit_db.sqlite` produzione). No più scrittura `paradata_<sito>.graphml` separato per row-paradata. |
| **H** | Pre-load existing `(us, unita_tipo)` keys (e `numero_inventario`, `(periodo, fase)`) per skip-if-exists. Re-import = no-op senza UNIQUE-collision rollback. Defensive code-path preservato per integrity errors veri. |
| **M** | `_write_rapporti` default `edge_type='generic_connection'` quando uno degli endpoint è paradata (`overlies` non valido US↔Document per s3dgraphy connection rules). Cross-kind edges emettono `>>` direttamente, niente più warning + auto-demote a generic_connection. |
| **R** | `_PARADATA_NODEDUP_UTS = {DOC, Combinar, Extractor, property}`: skippa dedup-by-identity per queste 4 famiglie. Counter `paradata_seq[(unita_tipo, base_us)] → int` per suffix incrementale (`material`, `material_2`, `material_3`). Original label in `d_stratigrafica`. Idempotency tramite `existing_paradata: dict[(label, ut), list[(us, node_uuid)]]` consumato in ordine sui re-import. |
| **S** | `_write_us_rows` ritorna nuovo dict out `us_by_yed_id_out: dict[yed_id, str]` con il us value ATTUALE scritto (post-suffix). `import_yed_raw` lo usa per costruire `id_to_label` → rapporti target risolvono al per-occurrence us value (`01_2` invece di `01` condiviso). |
| **T** | `_write_rapporti` con `_INVERSE_TOKEN` map e accumulator `rapporti_by_node`: per ogni edge yEd `a→b` scrive forward su a's row E inverse (`<<`, `Coperto da`, etc.) su b's row. DOCs ora hanno rapporti entranti visibili nel form Scheda US. Reader pyarchinit (`graph_projector._enrich_into:706+`) dedupa via stable edge-id quindi reciprocità è zero-cost in rappresentazione grafica. |

In `modules/s3dgraphy/sync/yed_classifier.py`:

| ID | Sintesi |
|---|---|
| **D** | `ClassificationKind.EXTRACTOR = "extractor"` aggiunto al 14° enum value; regex `^E\.\d+` matcha pattern Extractor canonical EM. |
| **I** | `_detect_bpmn_kind(node_element, Y_NS)` helper: legge `<y:Property name="...dataObjectType" value="DATA_OBJECT_TYPE_PLAIN"/>` → DOCUMENT, `name="...type" value="ARTIFACT_TYPE_ANNOTATION"` → PROPERTY. BPMN signal vince sul label fallback. Risolve `D.NN` (BPMN data-object) → DOCUMENT vs `D.NN.MM` (plain) → EXTRACTOR. Senza, dedup pre-Bug-R collassava entrambi nella stessa riga, drop edges Extractor→Document. |

In `modules/s3dgraphy/sync/graph_projector.py`:

| ID | Sintesi |
|---|---|
| **K** | `_PARADATA_UNITA_TIPO_TO_CLASS_PATH` + `_PARADATA_CLASS_TO_UNITA_TIPO` maps. Composite-key index `nodes_by_key: dict[(name, unita_tipo), node]` con slot `__STRAT__` per placeholder bridge. Sostituisce `strat_by_name: dict[name, node]` (name-only collisions). `_create_paradata_node_for_unita_tipo()` + `_create_stratigraphic_node_for_unita_tipo()` helper per create-on-demand. Cleanup orphan `__STRAT__` solo per nomi con paradata-row matching (preserva nodi cross-sito del bridge). |
| **N** | `populate_graph` riordinato: `_propagate_node_uuid_and_us` BEFORE `_enrich_into` (era post). `_enrich_into` ora composite-key aware (`nodes_by_us_ut` + `nodes_by_name` indices). Family-preference target resolver (`_PARADATA_UTS` frozenset + `_ut_family()` helper). Risolve "edges added pre-replacement aliased to wrong class" warning chain. |
| **P** | `_create_paradata_node_for_unita_tipo` ora ritorna `StratigraphicUnit` Python class con `attributes['unita_tipo']='DOC'/'Combinar'/etc.` (era `DocumentNode`/`CombinerNode`/`ExtractorNode`/`PropertyNode`). Render dentro swimlane GraphMLExporter via dispatch by `unita_tipo` attr; isolated paradata classes (Bug O approach) reverted perché finivano OUT-of-swimlane senza edges. |

In `modules/s3dgraphy/sync/graphml_writer.py`:

| ID | Sintesi |
|---|---|
| **Q** | `_VISUAL_BY_UNITA_TIPO`: aggiunto entry `"USV"` mirroring `"USVs"` (blue parallelogram `#248FE7`, black fill `#000000`, white plain text). pyarchinit canonical `unita_tipo='USV'` ora rendered con palette EM 1.5 corretta (era rectangle red-border `#9B3333` default fallback). `_resolve_display_label`: paradata kinds preferiscono `descrizione` (= `d_stratigrafica`) → property label = `material` (non `propertymaterial`); DOC/Extractor/Combinar = label originale (non `D.<us_suffix>`). |

In `modules/s3dgraphy/sync/graphml_writer.py:_filter_by_site`:

Branch `isinstance(StratigraphicNode)` ora copre anche le row-paradata istanze (Bug P le ha rese StratigraphicUnit). Nessuna logica filter-side aggiuntiva richiesta dopo refactor.

In `gui/yed_import_dialog.py`:

| ID | Sintesi |
|---|---|
| **J** | `_kind_choices()` lista include `ClassificationKind.EXTRACTOR` (Bug D enum aggiunto ma dialog combobox non aggiornato → `ValueError: 'extractor' is not in list` quando wizard incontra nodo Extractor). |

**Test delta**: 311 → 329 (+18 regression test), 0 regression, AC-2 byte-identical preservato. Coverage espansa per: Bug E strip helper edge cases (paradata fallback + identity variants), Bug F token dispatch per famiglia, Bug G classification destination layout, Bug H pre-existing-skip idempotency, Bug I BPMN-aware classifier, Bug J wizard combobox, Bug K composite-key projector, Bug N row-paradata via StratigraphicNode, Bug R B1 no-dedup multi-folder, Bug S rapporti per-occurrence target.

**Predecessore**: `[yed-aware-import]` (2026-05-14, commit `cbc2a5b7`). Rollout originale del 6+3 milestone yE-A → yE-Closure. Il fastfix corregge i bug residui emersi nei manual test su 9 db reali.

### English

**Progressive yE-D fastfix batch A→T** (pyarchinit tag `yed-fastfix-5.8.5-alpha`, commit `a5e8502b` on `Stratigraph_00001`). 19 bugs surfaced through manual testing on `pyarchinit_test{002..010}.sqlite` — single cumulative commit after iterations `cartella senza nome 7→14`. pyarchinit suite 311 → 354 → **329 after refactor** (+18 regression tests). AC-2 byte-identical preserved.

**Main trade-off (Bug R)**: multi-folder visibility chosen over identity-dedup for paradata kinds. `material`, `D.01`, `position` referenced cross-folder now yield N us_table rows (one per yEd occurrence, with `us` suffix `_2`/`_3`, and `d_stratigrafica` = original label) — restores the visual fan-out in the re-exported yEd graphml. Identity-dedup of `D.001` / `D.001-2` / `D.001bis` variants collapsing into one row lost; future recovery via yE-F design (single row + `other_locations` + render-time fan-out).

**Tag released:**

| Milestone | Tag | Commit |
|---|---|---|
| yE-D Fastfix batch A→T | `yed-fastfix-5.8.5-alpha` | `a5e8502b` |

(Versioning: `5.8.4-alpha` reserved for internal dry-run between Bug E and Bug R; public release jumps to `5.8.5-alpha`.)

**19 bugs by module** (see Italian tables above for full descriptions): `yed_import_pipeline.py` (A, B, C, E, F, G, H, M, R, S, T — 11 fixes), `yed_classifier.py` (D EXTRACTOR enum + regex, I BPMN-aware classification — 2 fixes), `graph_projector.py` (K composite-key + create-on-demand helpers, N reorder + family-preference, P row-paradata via StratigraphicNode-class — 3 fixes), `graphml_writer.py` (Q USV palette + property label — 1 fix), `yed_import_dialog.py` (J wizard combobox — 1 fix). Test increment: 311 → 329.

**Predecessor**: `[yed-aware-import]` (2026-05-14, commit `cbc2a5b7`). Original 6+3 milestone rollout (yE-A → yE-Closure). The fastfix corrects residual bugs emerged in manual tests across 9 real DBs.

---

## [yed-aware-import] — 2026-05-14

### Italiano

**Rollout `yEd-aware graphml import` completo** (pyarchinit tags `yed-import-foundation-5.7.5-alpha` → `yed-import-closure-5.8.3-alpha`). 6 milestone yE + 1 dependency bump (s3dgraphy 0.1.42) + 3 PG-pottery hotfix in 3 giorni (2026-05-12 → 2026-05-14). Suite pyarchinit 298 → 354 (+56 test). AC-2 byte-identical preservato attraverso tutti i 10 tag.

**Tag rilasciati nella rollout:**

| Milestone | Tag | Commit |
|---|---|---|
| yE-A Foundation (detector) | `yed-import-foundation-5.7.5-alpha` | `eb4fba81` |
| yE-B Classifier (13 kind) | `yed-import-classifier-5.7.6-alpha` | `640b4e83` |
| yE-C Parsers (period + folder) | `yed-import-parsers-5.7.7-alpha` | `5d666c67` |
| yE-D Pipeline (orchestrator + 4 policies + paradata) | `yed-import-pipeline-5.8.0-alpha` | `bfd9c858` |
| s3dgraphy bump 0.1.42 (RSF spolia) | `s3dgraphy-bump-5.8.1-alpha` | `7f5f82a8` |
| yE-E Dialog UX (QWizard + sidecar) | `yed-import-dialog-5.8.2-alpha` | `7120dc23` |
| pg-pottery fix (bidirectional coercion) | `pg-pottery-fix-5.8.2.1-alpha` | `2788ccf7` |
| pg-pottery belt-and-braces | `pg-pottery-fix-belt-and-braces-5.8.2.2-alpha` | `3f6956d2` |
| pg-pottery typefix (decl Int→Text) | `pg-pottery-typefix-5.8.2.3-alpha` | `3f30d368` |
| yE-Closure (sign-off + tutorial 36) | `yed-import-closure-5.8.3-alpha` | `cbc2a5b7` |

**Nuovi simboli pubblici (yE-A → yE-Closure):**

In `modules/s3dgraphy/sync/`:

| Simbolo | Modulo | Ruolo |
|---|---|---|
| `detect_flavor(graphml_path) -> 'yed-raw'\|'pyarchinit-projected'` | `yed_detector.py` | Riconosce se un graphml è autorato in yEd raw o esportato da pyarchinit (presenza `pyarchinit.*` data keys). |
| `ClassificationKind` (Enum, 13 values) | `yed_classifier.py` | US_REAL / US_MASONRY / US_DOCUMENTARY / USV_VIRTUAL / USV_FORMAL / **REUSED_SPECIAL_FIND** (RSF, 5.8.1) / SPECIAL_FIND / VIRTUAL_FIND / DOCUMENT / COMBINER / PROPERTY / UNKNOWN / SKIP. |
| `ClassifiedNode` (dataclass) | `yed_classifier.py` | `yed_id` + `label` + `auto_kind` + `user_kind` + `extra_attrs`. |
| `classify_leaves(graphml_path, rules=None) -> list[ClassifiedNode]` | `yed_classifier.py` | Regex order-sensitive: USVs/USVn → USVf; USV → USV_VIRTUAL; USM → US_MASONRY; USD → US_DOCUMENTARY; US → US_REAL; VSF → VIRTUAL_FIND; **RSF → REUSED_SPECIAL_FIND**; SF → SPECIAL_FIND; D./C. → DOCUMENT/COMBINER; keyword `material/position/width/...` → PROPERTY. |
| `DEFAULT_CLASSIFIER_RULES` | `yed_classifier.py` | Lista `(regex, kind)` ordinata. |
| `PeriodCandidate` (dataclass) | `yed_table_parser.py` | TableNode row → `yed_row_id`, `auto_label`/`user_label`, `auto_periodo`/`auto_fase`/`user_periodo`/`user_fase`, `member_yed_ids`, `y_min`/`y_max`. |
| `extract_periods(graphml_path) -> list[PeriodCandidate]` | `yed_table_parser.py` | Trova `<y:TableNode>` con righe; mappa colonne → period/phase. |
| `FolderCandidate` (dataclass) | `yed_group_walker.py` | Group folder → `yed_id`, `full_label`, `auto_dimension`/`user_dimension`, `auto_value`/`user_value`, `member_yed_ids`, `nested_folder_ids`, `parent_folder_id`. |
| `walk_folders(graphml_path) -> list[FolderCandidate]` | `yed_group_walker.py` | Walka i group folder ricorsivamente. Auto-dimension da prefix label (VA→attivita / AR→area / SR→struttura / ST→settore / AM→ambient / SG→saggio / QP→quad_par). |
| `DEFAULT_FOLDER_PREFIX_MAP` | `yed_group_walker.py` | dict `prefix → dimension`. |
| `FolderEdgePolicy` (StrEnum) | `yed_rapporti_policy.py` | SKIP / FAN_OUT / REPRESENTATIVE / SYNTHETIC. |
| `FolderEdge`, `FolderEdgeReport`, `ExpandedRapporti` (dataclasses) | `yed_rapporti_policy.py` | Modello dati edges + report classificato + risultato espanso (rapporti list + synthetic_us_rows). |
| `analyze_edges(graphml, classified, folders) -> FolderEdgeReport` | `yed_rapporti_policy.py` | Splitta gli edge in leaf-to-leaf / folder-touching / folder self-loops (sempre filtrati). |
| `apply_policy(report, policy, *, all_folders, classified) -> ExpandedRapporti` | `yed_rapporti_policy.py` | Applica una delle 4 policy attive. |
| `YedOverrides` (dataclass) | `yed_import_pipeline.py` | User diffs (5.8.2-alpha): `classifier: dict[yed_id, ClassificationKind]`, `periods`, `folders`, `policy`. |
| `apply_overrides_to_drafts(drafts, overrides) -> dict` | `yed_import_pipeline.py` | Pure function: returna nuovo drafts con `user_*` valorizzati. |
| `import_yed_raw(handle, graphml_path, sito, drafts, *, policy=SKIP, dry_run=False, overrides=None) -> IngestResult` | `yed_import_pipeline.py` | **Orchestrator principale.** Atomic transaction via `engine.begin()`. DbHandle PG+SQLite. `overrides=None` = comportamento yE-D hardcoded-defaults. `dry_run=True` = `_DryRunRollback` sentinel (PG-C heritage). |
| `_classify_destination(classified)` | `yed_import_pipeline.py` | Buckets: sql_us (5 kind incl. USV* + RSF), sql_inv (SPECIAL_FIND), paradata (4 kind), skipped. |
| `_resolve_unita_tipo(c)` | `yed_import_pipeline.py` | Mappa ClassifiedNode → unita_tipo str. USV_FORMAL deriva il prefix dal label (USVs/USVn/USVc). |
| `_write_us_rows`, `_write_inventario_rows`, `_write_periodizzazione_rows`, `_apply_yed_folder_dimensions`, `_write_rapporti`, `_write_paradata_via_store` | `yed_import_pipeline.py` | 5 standalone SQL write functions. Path B per PropertyNode (no US linkage). |

In `modules/s3dgraphy/sync/graph_ingestor.py`:

| Simbolo | Note |
|---|---|
| Branch hook in `populate_list()` (lines 166-216) | yEd-raw detection + dispatch + RETURN `import_yed_raw()` result. Legacy `_run()` path UNCHANGED per pyarchinit-projected (AC-2 sacred). yE-E (5.8.2-alpha) extension: probes `QApplication.instance()` e apre `YedImportDialog` se interattivo. |
| `_S3DGRAPHY_TYPE_TO_UNITA_TIPO` | Aggiunti 2 entry: `"VirtualActivity": "VA"` (5.8.0-alpha, SYNTHETIC policy) + `"ReusedSpecialFind": "RSF"` (5.8.1-alpha, s3dgraphy 0.1.42 spolia). |

In `gui/`:

| Simbolo | Modulo | Ruolo |
|---|---|---|
| `YedImportDialog(QWizard)` | `gui/yed_import_dialog.py` | 5-page wizard: classifier / periods / folders / rapporti policy / preview. |
| `_ClassifierPage`, `_PeriodsPage`, `_FoldersPage`, `_RapportiPolicyPage`, `_PreviewPage` | `gui/yed_import_dialog.py` | QWizardPage subclasses. |
| `save_sidecar(graphml, overrides) -> Path` | `gui/yed_import_dialog.py` | Persist YedOverrides in `<graphml>.yed_overrides.json` schema versionato. |
| `load_sidecar(graphml) -> YedOverrides` | `gui/yed_import_dialog.py` | Pre-populate wizard. Forward-compat: unknown ClassificationKind values skipped. |
| `sidecar_path(graphml) -> Path` | `gui/yed_import_dialog.py` | Helper path computation. |

In `scripts/`:

| Simbolo | Modulo | Ruolo |
|---|---|---|
| `import_yed_graphml.py` (CLI) | `scripts/import_yed_graphml.py` | argparse: `<graphml>` + `--site` + `--db|--conn-str` mutex + `--policy {skip|fan_out|representative|synthetic}` + `--overrides PATH` (5.8.2-alpha) + `--dry-run` + `--auto-defaults` (no-op forward-compat) + `-v`. |

In `modules/db/pyarchinit_db_manager.py`:

| Simbolo | Note |
|---|---|
| `_normalize_query_params(params, table_class_name)` | **Bidirectional coercion** (5.8.2.1-alpha pg-pottery-fix): str + numeric col → coerce numeric; int/float + str col → coerce str. Bool escluso. Mappato BEFORE cache lookup (pg-media-fix-5.7.9.1-alpha pattern). |
| `query_bool` body (line 2996-3010) | **Belt-and-braces** (5.8.2.2-alpha): stessa coercion bidirezionale inline nel loop, in caso `_normalize_query_params` venga bypassato (stale `sys.modules`). |

In `modules/db/structures/`:

| File | Cambio | Tag |
|---|---|---|
| `Pottery_table.py:19` | `Column('us', Integer)` → `Column('us', Text)` | `pg-pottery-typefix-5.8.2.3-alpha` |
| `US_table.py:20` | `Column('us', Integer)` → `Column('us', Text)` | `pg-pottery-typefix-5.8.2.3-alpha` |

ORM declarations allineate al PG schema reale (TEXT). SQLite type-loose unaffected.

In `scripts/modules_installer.py`:

| Simbolo | Note |
|---|---|
| `_cleanup_stale_dists(package_name)` | NUOVO (5.8.1-alpha): rimuove `<pkg>-*.dist-info/` dirs in `ext_libs/` + `<pkg>/__pycache__/` prima di `pip install --upgrade`. Risolve il pile-up storico di `s3dgraphy-0.1.40.dist-info` + `0.1.41.dist-info` + `0.1.42.dist-info` side-by-side. |
| `_extract_pkg_name(requirement)` | NUOVO: estrae nome canonico da requirement line (PyPI normalisation: lowercase + underscore→dash). |

**Test count finale post-rollout**: 354 passed / 42 skipped (PG-L1 require psycopg2 — 6 tests). Up from 298 a phase3-pgcompat closure (2026-05-11), **+56 test in 3 giorni**.

**Animazioni / Tutorial**: Tutorial 36 (`docs/tutorials/<lang>/36_extended_matrix_s3dgraphy.md`) esteso in **IT + EN** con sezione "5. yEd-aware Import" coprendo l'intero rollout end-to-end. Altre 8 lingue (de/es/fr/ar/ca/ro/pt/el) deferite a batch separato via `tutorial-updater` agent.

**Dev-log master**: `docs/superpowers/dev-log/T5.4_PyArchInit_Dev_Log.md` prepended con sezioni yE-Closure + yE-E + yE-D.

### English

**`yEd-aware graphml import` rollout complete** (pyarchinit tags `yed-import-foundation-5.7.5-alpha` → `yed-import-closure-5.8.3-alpha`). 6 yE milestones + 1 dependency bump (s3dgraphy 0.1.42) + 3 PG-pottery hotfixes in 3 days (2026-05-12 → 2026-05-14). pyarchinit test suite 298 → 354 (+56 tests). AC-2 byte-identical preserved across all 10 tags.

**Public symbols added** (see Italian table above for the full list): `detect_flavor`, `ClassificationKind` enum (13 values), `classify_leaves`, `PeriodCandidate`/`extract_periods`, `FolderCandidate`/`walk_folders`, `FolderEdgePolicy` (4 active policies), `analyze_edges`, `apply_policy`, `ExpandedRapporti`, `import_yed_raw` orchestrator (with `overrides: YedOverrides | None` parameter from 5.8.2-alpha), `YedOverrides` dataclass, `apply_overrides_to_drafts`, `YedImportDialog(QWizard)` + 5 page subclasses, `save_sidecar`/`load_sidecar`/`sidecar_path`, CLI `scripts/import_yed_graphml.py` with `--overrides PATH` flag.

**Modified internals**: `_normalize_query_params` extended to bidirectional coercion (pg-media-fix-5.7.9.1-alpha + pg-pottery-fix-5.8.2.1-alpha lineage) + inline defensive coercion in `query_bool` body (belt-and-braces, 5.8.2.2-alpha). `_S3DGRAPHY_TYPE_TO_UNITA_TIPO` map extended with `VirtualActivity → VA` and `ReusedSpecialFind → RSF`. `Pottery_table.us` + `US_table.us` ORM declarations aligned to TEXT (matching PG schema; pg-pottery-typefix-5.8.2.3-alpha).

**Tooling addition**: `scripts/modules_installer.py` now auto-cleans stale `<pkg>-*.dist-info/` directories in `ext_libs/` before every `pip install --upgrade` (5.8.1-alpha, fix for user-reported side-by-side dist-info pile-up).

**Final test count**: 354 passed / 42 skipped. AC-2 preserved across all 10 tags.

**Tutorials**: Tutorial 36 (`docs/tutorials/<lang>/36_extended_matrix_s3dgraphy.md`) extended IT + EN with section "5. yEd-aware Import". Other 8 languages deferred to batch via `tutorial-updater` agent.

---

## [phase3-pgcompat] — 2026-05-11

### Italiano

**Aggiornamento doc API per Phase 3 — PostgreSQL compatibility refactor del s3dgraphy bridge** (pyarchinit tags `phase3-pgcompat-shim-5.6.2-alpha` -> `phase3-pgcompat-consolidation-5.7.4-alpha`).

Phase 3 ha eseguito il flipping completo di tutta la sync pipeline da `sqlite3.connect()` raw a SQLAlchemy + `DbHandle` shim. Sei tag rilasciati in 2 giorni (2026-05-10 -> 2026-05-11), zero residui `sqlite3.connect()` in `modules/s3dgraphy/sync/`. AC-2 byte-identical preservato dall'inizio alla fine.

**Tag rilasciati:**

| Milestone | Tag | Commit |
|---|---|---|
| Foundation | `phase3-pgcompat-shim-5.6.2-alpha` | `7420a6cc` |
| PG-A | `phase3-pgcompat-a-migration-5.7.0-alpha` | `45803d83` |
| PG-B | `phase3-pgcompat-b-export-5.7.1-alpha` | `2121369e` |
| PG-C | `phase3-pgcompat-c-import-5.7.2-alpha` | `cf6ed26e` |
| PG-D | `phase3-pgcompat-d-paradata-5.7.3-alpha` | `b8d73058` |
| Consolidation | `phase3-pgcompat-consolidation-5.7.4-alpha` | `2446b555` |

**Nuovi simboli pubblici (Phase 3):**

In `modules/s3dgraphy/sync/`:

| Simbolo | Modulo | Ruolo |
|---|---|---|
| `DbHandle` | `_db_handle.py` | Wrapper leggero attorno a un engine SQLAlchemy + `sqlite_path` opzionale |
| `_resolve_db_handle(arg)` | `_db_handle.py` | Shim che accetta `Path \| DbHandle \| str` e ritorna un `DbHandle`; entry point backwards-compatible per tutte le API di sync |
| `_conn_slug(handle)` | `_workspace.py` | Slug filesystem-safe per connessioni PG (formato `host_port_dbname`) |
| `_resolve_workspace_dir(handle, sito)` | `_workspace.py` | Ritorna la workspace dir per-sito: SQLite=`handle.sqlite_path.parent`, PG=`<root>/<conn_slug>/<sito>/` |
| `_resolve_workspace_root()` | `_workspace.py` | NUOVO in Consolidation: fallback a 3 livelli (env var `PYARCHINIT_WORKSPACE_DIR` > QSettings `pyarchinit/paradata_workspace` > default `~/pyarchinit/pyarchinit_DB_folder`) |
| `_DryRunRollback` | `graph_ingestor.py` | Sentinel exception per rollback dry-run in `populate_list` |
| `load_sqlite_into_pg(sqlite_path, engine)` | test fixture helper | Mirror di una fixture SQLite in uno schema PG per test cross-engine |

In `scripts/migrations/`:

| Simbolo | Modulo | Ruolo |
|---|---|---|
| `_columns_of(handle, table)` | `_2026_05_node_uuid_backfill_lib.py` | Listing colonne engine-agnostic che rimpiazza `PRAGMA table_info` |

In `gui/pyarchinitConfigDialog.py` (Consolidation):

| Elemento UI | Ruolo |
|---|---|
| Sezione "Paradata Workspace" (QGroupBox) | Nuova sezione nel tab DB Sync; legge/scrive QSettings `pyarchinit/paradata_workspace` con pulsanti Browse + Reset + signal `editingFinished` + `sync()` difensivo |

**Note sulla regenerazione api-docs:**

Due moduli nuovi sotto `modules/s3dgraphy/sync/` hanno nome con prefisso `_` (privato convenzionale):
- `_db_handle.py` (Foundation) — definisce la classe `DbHandle` e lo shim `_resolve_db_handle`
- `_workspace.py` (PG-D + Consolidation) — risoluzione path workspace

Entrambi NON sono attualmente nella nav di `mkdocs.yml` poiché la generatrice salta i moduli underscore-prefissati. Aggiungerli alla nav è deferito alla prossima rigenerazione API completa o a un follow-up doc commit dedicato; i loro docstring sono già aggiornati nel source upstream e popoleranno automaticamente le pagine `.md` generate.

**Decisioni di design Phase 3:**

- Foundation introduce `DbHandle` come thin wrapper: solo `engine` (SQLAlchemy) + `sqlite_path` opzionale (per back-compat su SQLite). Nessuna logica di dispatch nello shim — i call site possono scegliere se branch su `handle.is_postgres`.
- `db_path` keyword preservato su tutte le API pubbliche per back-compat (`Path | DbHandle | str` accepted); rename a `db_input` deferito a Phase 4 / 5.8.x con DeprecationWarning cycle.
- SQLite filesystem behavior byte-identical preservato attraverso ogni milestone (workspace dir per ParadataStore/GroupStore = `db_path.parent`, AC-2 byte-identical preservato).
- PG workspace separa per connessione + per sito (`<root>/<host_port_dbname>/<sito>/`); root configurabile via env var / QSettings / default in Consolidation.
- `_DryRunRollback` sentinel pattern in PG-C garantisce rollback completo del transazione in dry-run mode senza usare savepoint engine-specific.

### English

**API doc update for Phase 3 — s3dgraphy bridge PostgreSQL compatibility refactor** (pyarchinit tags `phase3-pgcompat-shim-5.6.2-alpha` -> `phase3-pgcompat-consolidation-5.7.4-alpha`).

Phase 3 completed the full flip of the sync pipeline from raw `sqlite3.connect()` to SQLAlchemy + `DbHandle` shim. Six tags shipped over 2 days (2026-05-10 -> 2026-05-11), zero residual `sqlite3.connect()` in `modules/s3dgraphy/sync/`. AC-2 byte-identical preserved end-to-end.

**Tags shipped:**

| Milestone | Tag | Commit |
|---|---|---|
| Foundation | `phase3-pgcompat-shim-5.6.2-alpha` | `7420a6cc` |
| PG-A | `phase3-pgcompat-a-migration-5.7.0-alpha` | `45803d83` |
| PG-B | `phase3-pgcompat-b-export-5.7.1-alpha` | `2121369e` |
| PG-C | `phase3-pgcompat-c-import-5.7.2-alpha` | `cf6ed26e` |
| PG-D | `phase3-pgcompat-d-paradata-5.7.3-alpha` | `b8d73058` |
| Consolidation | `phase3-pgcompat-consolidation-5.7.4-alpha` | `2446b555` |

**New public symbols (Phase 3):**

In `modules/s3dgraphy/sync/`:

| Symbol | Module | Role |
|---|---|---|
| `DbHandle` | `_db_handle.py` | Lightweight wrapper around a SQLAlchemy engine + optional `sqlite_path` |
| `_resolve_db_handle(arg)` | `_db_handle.py` | Shim that accepts `Path \| DbHandle \| str` and returns a `DbHandle`; backwards-compatible entry point for all sync APIs |
| `_conn_slug(handle)` | `_workspace.py` | Filesystem-safe slug for PG connections (format `host_port_dbname`) |
| `_resolve_workspace_dir(handle, sito)` | `_workspace.py` | Returns per-site workspace dir: SQLite=`handle.sqlite_path.parent`, PG=`<root>/<conn_slug>/<sito>/` |
| `_resolve_workspace_root()` | `_workspace.py` | NEW in Consolidation: 3-tier fallback (env var `PYARCHINIT_WORKSPACE_DIR` > QSettings `pyarchinit/paradata_workspace` > default `~/pyarchinit/pyarchinit_DB_folder`) |
| `_DryRunRollback` | `graph_ingestor.py` | Sentinel exception for dry-run rollback in `populate_list` |
| `load_sqlite_into_pg(sqlite_path, engine)` | test fixture helper | Mirrors a SQLite fixture into a PG schema for cross-engine tests |

In `scripts/migrations/`:

| Symbol | Module | Role |
|---|---|---|
| `_columns_of(handle, table)` | `_2026_05_node_uuid_backfill_lib.py` | Engine-agnostic column listing replacing `PRAGMA table_info` |

In `gui/pyarchinitConfigDialog.py` (Consolidation):

| UI element | Role |
|---|---|
| "Paradata Workspace" QGroupBox | New section in the DB Sync tab; reads/writes QSettings `pyarchinit/paradata_workspace` with Browse + Reset buttons + `editingFinished` signal + defensive `sync()` |

**Notes on api-docs regeneration:**

Two new modules under `modules/s3dgraphy/sync/` are named with a `_` prefix (conventional private modules):
- `_db_handle.py` (Foundation) — defines the `DbHandle` class and the `_resolve_db_handle` shim
- `_workspace.py` (PG-D + Consolidation) — workspace path resolution

Neither is currently in `mkdocs.yml` nav since the generator skips underscore-prefixed modules. Adding them to the nav is deferred to the next full API regen or a follow-up doc commit; their docstrings are already updated in the upstream source and will populate the auto-generated `.md` pages automatically.

**Phase 3 design decisions:**

- Foundation introduces `DbHandle` as a thin wrapper: just an `engine` (SQLAlchemy) + optional `sqlite_path` (for SQLite back-compat). No dispatch logic in the shim itself — call sites can choose whether to branch on `handle.is_postgres`.
- `db_path` keyword preserved across all public APIs for back-compat (`Path | DbHandle | str` accepted); rename to `db_input` deferred to Phase 4 / 5.8.x with DeprecationWarning cycle.
- SQLite filesystem behavior preserved byte-identically through every milestone (workspace dir for ParadataStore/GroupStore = `db_path.parent`, AC-2 byte-identical preserved).
- PG workspace splits per connection + per site (`<root>/<host_port_dbname>/<sito>/`); root is configurable via env var / QSettings / default in Consolidation.
- `_DryRunRollback` sentinel pattern in PG-C ensures full transaction rollback in dry-run mode without using engine-specific savepoints.

---

## [ai07-locationnodegroup] — 2026-05-10

### Italiano

**Aggiornamento doc API per AI07 — `LocationNodeGroup` migration + AI08-F1 m:n hierarchical** (tag pyarchinit `phase2-ai07-locationnodegroup-5.6.0-alpha`).

Rigenerati 14 file `.md` per i moduli sotto `modules/s3dgraphy/sync/` riflettendo i nuovi simboli AI07. Aggiornato `API_INDEX.md` con +38 classi e +49 funzioni rispetto allo snapshot 2026-05-09.

**Nuovi simboli pubblici (AI07):**

| Simbolo | Modulo | Ruolo |
|---|---|---|
| `compute_primary` | `graph_projector.py` | Selezione `is_primary` per US con membership multiple |
| `DEFAULT_PRIMARY_PRIORITY` | `graph_projector.py` | Ordine priorità default (struttura > attivita > area > ...) |
| `_emit_toponym_chain` | `graph_projector.py` | Stage 3: emette catena ricorsiva LocationNodeGroup(kind='toponym') da `site_table` |
| `_resolve_node_class_and_kind` | `group_projector.py` | Mapping pyarchinit dimension → (s3dgraphy class, kind enum) |
| `_GROUP_KIND_TO_S3D` | `group_projector.py` | Tabella di dispatch |
| `_promote_legacy_activitynodegroup` | `graph_ingestor.py` | Stage B re-import: up-conversion in-memory di file 5.5.x legacy |
| `SQL_BACKED_KINDS_SPATIAL` | `graph_ingestor.py` | Set delle 6 dimensioni spaziali |
| `_DIM_TO_KIND` | `graph_ingestor.py` | Mapping dim → LocationNodeGroup.kind (study/functional) |
| `CycleDetectedError` | `graph_ingestor.py` | Eccezione del walker ricorsivo |
| `_apply_group_folders_to_sql` | `graph_ingestor.py` | **Riscritto ricorsivo** (signature invariata) — descende in folder yEd nesting |
| `_resolve_group_visual` | `graphml_writer.py` | Lookup palette: dimension → kind enum → defaults |
| `_inject_other_locations_data` | `graphml_writer.py` | Stage 4f: emette `<data key="s3d:other_locations">` su nodi US |
| `_inject_other_locations_badges` | `graphml_writer.py` | Stage 4g: render badge inline yEd `<y:NodeLabel>` (sandwich position) |
| `_GROUP_KIND_PALETTE` | `graphml_writer.py` | **Esteso** con 3 chiavi kind (toponym/study/functional) oltre alle 8 dim |
| `KNOWN_EDGE_TYPES` | `edge_registry.py` | Frozenset delle edge type accettate (strutturali ∪ paradata) |
| `_STRUCTURAL_NON_PARADATA_EDGES` | `edge_registry.py` | Override per evitare classificazione errata di `is_in_location` |

**Decisioni di design Emanuel** (issue [zalmoxes-laran/s3Dgraphy#5](https://github.com/zalmoxes-laran/s3Dgraphy/issues/5)):
- Q1: `attivita` resta `ActivityNodeGroup` (non deprecato)
- Q2: la libreria 0.1.41 legge `ActivityNodeGroup + group_kind` come opaco; up-conversion vive nel projector di pyarchinit (consumer-side)
- Multi-projection georef: siblings paritari via P161
- Toponym chain: endorsed, dedupe cross-site con UUID deterministico

### English

**API doc update for AI07 — `LocationNodeGroup` migration + AI08-F1 m:n hierarchical** (pyarchinit tag `phase2-ai07-locationnodegroup-5.6.0-alpha`).

Regenerated 14 `.md` files for modules under `modules/s3dgraphy/sync/` reflecting the new AI07 symbols. Updated `API_INDEX.md` with +38 classes and +49 functions vs the 2026-05-09 snapshot.

**New public symbols (AI07):**

| Symbol | Module | Role |
|---|---|---|
| `compute_primary` | `graph_projector.py` | `is_primary` selection per US with multiple memberships |
| `DEFAULT_PRIMARY_PRIORITY` | `graph_projector.py` | Default priority order (struttura > attivita > area > ...) |
| `_emit_toponym_chain` | `graph_projector.py` | Stage 3: recursive LocationNodeGroup(kind='toponym') chain from `site_table` |
| `_resolve_node_class_and_kind` | `group_projector.py` | Mapping pyarchinit dimension → (s3dgraphy class, kind enum) |
| `_GROUP_KIND_TO_S3D` | `group_projector.py` | Dispatch table |
| `_promote_legacy_activitynodegroup` | `graph_ingestor.py` | Stage B re-import: in-memory up-conversion of legacy 5.5.x files |
| `SQL_BACKED_KINDS_SPATIAL` | `graph_ingestor.py` | Set of the 6 spatial dimensions |
| `_DIM_TO_KIND` | `graph_ingestor.py` | Mapping dim → LocationNodeGroup.kind (study/functional) |
| `CycleDetectedError` | `graph_ingestor.py` | Recursive walker exception |
| `_apply_group_folders_to_sql` | `graph_ingestor.py` | **Rewritten recursive** (signature unchanged) — descends into yEd folder nesting |
| `_resolve_group_visual` | `graphml_writer.py` | Palette lookup: dimension → kind enum → defaults |
| `_inject_other_locations_data` | `graphml_writer.py` | Stage 4f: emits `<data key="s3d:other_locations">` on US nodes |
| `_inject_other_locations_badges` | `graphml_writer.py` | Stage 4g: inline yEd `<y:NodeLabel>` badges (sandwich position) |
| `_GROUP_KIND_PALETTE` | `graphml_writer.py` | **Extended** with 3 kind keys (toponym/study/functional) on top of the 8 dim keys |
| `KNOWN_EDGE_TYPES` | `edge_registry.py` | Frozenset of accepted edge types (structural ∪ paradata) |
| `_STRUCTURAL_NON_PARADATA_EDGES` | `edge_registry.py` | Override preventing misclassification of `is_in_location` |

**Emanuel's design decisions** (issue [zalmoxes-laran/s3Dgraphy#5](https://github.com/zalmoxes-laran/s3Dgraphy/issues/5)):
- Q1: `attivita` stays as `ActivityNodeGroup` (not deprecated)
- Q2: library 0.1.41 reads `ActivityNodeGroup + group_kind` as opaque; up-conversion lives in pyarchinit's projector (consumer-side)
- Multi-projection georef: paritary siblings via P161
- Toponym chain: endorsed, cross-site dedupe with deterministic UUID

---

## [s3dgraphy-sync-bridge] — 2026-05-09

### Italiano

**Aggiunta documentazione API per il bridge bidirezionale `pyarchinit ↔ s3dgraphy` (Phase 2: AI01 → AI08-F2).**

15 nuovi file `.md` generati via AST a partire da docstrings + signature dei moduli:

| Modulo | Elementi documentati | Ruolo |
|---|---|---|
| `modules/s3dgraphy/sync/__init__.py` | 1 | Public API + lazy `get_vocab_provider()` |
| `modules/s3dgraphy/sync/vocab_types.py` | 6 | Dataclasses: `EdgeType`, `Family`, `ParadataType`, `UnitType`, `VisualRule`, `VocabularyVersion` |
| `modules/s3dgraphy/sync/vocab_provider_core.py` | 15 | Parser dei pillars JSON di s3dgraphy + API di query |
| `modules/s3dgraphy/sync/vocab_provider.py` | 13 | Singleton Qt-aware con hot-reload |
| `modules/s3dgraphy/sync/uuid7.py` | 1 | Generatore UUID v7 monotonico (RFC 9562) |
| `modules/s3dgraphy/sync/edge_registry.py` | 4 | Stili archi EM 1.5 + classificazione paradata |
| `modules/s3dgraphy/sync/graph_projector.py` | 10 | Proiezione SQL → `s3dgraphy.Graph` (read-side) |
| `modules/s3dgraphy/sync/graph_ingestor.py` | 22 | Ingest GraphML → SQL atomico (write-side) |
| `modules/s3dgraphy/sync/graphml_writer.py` | 19 | Pipeline GraphML completa + per-dim visual style + folder injection |
| `modules/s3dgraphy/sync/paradata_store.py` | 25 | CRUD site-scoped per `paradata_<sito>.graphml` |
| `modules/s3dgraphy/sync/group_store.py` | 25 | CRUD site-scoped per `groups_<sito>.graphml` |
| `modules/s3dgraphy/sync/group_projector.py` | 4 | Specifiche di gruppo derivate da SQL + ad-hoc merge |
| `modules/s3dgraphy/sync/conflict_resolver.py` | 2 | Stub AI04 (sempre `GRAPH_WINS`); promozione in AI06+ |
| `modules/s3dgraphy/sync/ingest_result.py` | 3 | Risultato aggregato + record di conflitto |
| `modules/s3dgraphy/sync/_legacy_paradata_svgs.py` | 0 | SVG legacy (no-docstring) |

**Aggiornati anche gli indici principali:**

- `API_INDEX.md`:
  - +37 righe nella tabella **Classes** (inserite alfabeticamente).
    Principali: `GraphProjector`, `GraphIngestor`, `ParadataStore`, `GroupStore`, `VocabProvider`, `VocabProviderCore`, `IngestResult`, `ConflictResolver`, `GraphMLExportError`, plus 28 dataclasses/exceptions correlate.
  - +42 righe nella tabella **Functions** (alfabetiche). Include funzioni private dell'API interna (`_apply_group_folders_to_sql`, `_inject_group_folders`, `_propagate_node_uuid_and_us`, ecc.) per consultabilità durante review.

- `README.md`:
  - **Project Statistics** aggiornate: 543→558 file analizzati, 597→634 classi, 776→818 funzioni, 5157→5228 metodi.
  - 15 nuovi link nella sezione **Documentation** dopo l'anchor `matrix_graph_visualizer.py`.

**Tooling:** generato via `/tmp/gen_s3d_apidocs.py` (parsing AST + matching del template) e `/tmp/update_apiindex.py` (insert alfabetico + bump statistiche). Riproducibile: lanciando di nuovo gli script i file vengono rigenerati senza duplicati.

**Note di scope:** la documentazione API è **fuori dalla working tree git** del plugin (`/Users/enzo/Downloads/pyarchinit-code_dev/`), e non viene pushata su GitHub. Riflette i moduli implementati fino al tag `housekeeping-2026-05-09` (HEAD `c6a06a8c`).

### English

**Added API documentation for the bidirectional `pyarchinit ↔ s3dgraphy` bridge (Phase 2: AI01 → AI08-F2).**

15 new `.md` files generated via AST from each module's docstrings + signatures:

| Module | Documented elements | Role |
|---|---|---|
| `modules/s3dgraphy/sync/__init__.py` | 1 | Public API + lazy `get_vocab_provider()` |
| `modules/s3dgraphy/sync/vocab_types.py` | 6 | Dataclasses: `EdgeType`, `Family`, `ParadataType`, `UnitType`, `VisualRule`, `VocabularyVersion` |
| `modules/s3dgraphy/sync/vocab_provider_core.py` | 15 | s3dgraphy JSON pillars parser + query API |
| `modules/s3dgraphy/sync/vocab_provider.py` | 13 | Qt-aware singleton with hot-reload |
| `modules/s3dgraphy/sync/uuid7.py` | 1 | Monotonic UUID v7 generator (RFC 9562) |
| `modules/s3dgraphy/sync/edge_registry.py` | 4 | EM 1.5 edge styles + paradata classification |
| `modules/s3dgraphy/sync/graph_projector.py` | 10 | SQL → `s3dgraphy.Graph` projection (read-side) |
| `modules/s3dgraphy/sync/graph_ingestor.py` | 22 | Atomic GraphML → SQL ingest (write-side) |
| `modules/s3dgraphy/sync/graphml_writer.py` | 19 | Full GraphML pipeline + per-dim visual style + folder injection |
| `modules/s3dgraphy/sync/paradata_store.py` | 25 | Site-scoped CRUD for `paradata_<sito>.graphml` |
| `modules/s3dgraphy/sync/group_store.py` | 25 | Site-scoped CRUD for `groups_<sito>.graphml` |
| `modules/s3dgraphy/sync/group_projector.py` | 4 | SQL-derived group specs + ad-hoc merge |
| `modules/s3dgraphy/sync/conflict_resolver.py` | 2 | AI04 stub (always `GRAPH_WINS`); promoted in AI06+ |
| `modules/s3dgraphy/sync/ingest_result.py` | 3 | Aggregated result + conflict record |
| `modules/s3dgraphy/sync/_legacy_paradata_svgs.py` | 0 | Legacy SVGs (no docstrings) |

**Top-level indexes also updated:**

- `API_INDEX.md`:
  - +37 rows in the **Classes** table (alphabetically inserted).
    Highlights: `GraphProjector`, `GraphIngestor`, `ParadataStore`, `GroupStore`, `VocabProvider`, `VocabProviderCore`, `IngestResult`, `ConflictResolver`, `GraphMLExportError`, plus 28 related dataclasses/exceptions.
  - +42 rows in the **Functions** table (alphabetical). Includes internal-API private helpers (`_apply_group_folders_to_sql`, `_inject_group_folders`, `_propagate_node_uuid_and_us`, etc.) for review-time greppability.

- `README.md`:
  - **Project Statistics** bumped: 543→558 files, 597→634 classes, 776→818 functions, 5157→5228 methods.
  - 15 new links in the **Documentation** section, inserted after the `matrix_graph_visualizer.py` anchor.

**Tooling:** generated via `/tmp/gen_s3d_apidocs.py` (AST parsing + template matching) and `/tmp/update_apiindex.py` (alphabetical insert + stats bump). Reproducible: re-running the scripts regenerates the files without duplicates.

**Scope note:** the API documentation lives **outside the plugin git working tree** (`/Users/enzo/Downloads/pyarchinit-code_dev/`) and is not pushed to GitHub. It reflects modules implemented up to tag `housekeeping-2026-05-09` (HEAD `c6a06a8c`).

---

## [baseline] — 2026-05-01

### Italiano

Documentazione API generata inizialmente per `pyarchinit` (master + Stratigraph_00001 fino al tag `phase2-ai03-graphml-delegation-5.2.0-alpha`):

- 543 file Python analizzati
- 597 classi documentate (5157 metodi)
- 776 funzioni top-level
- File principali: `API_INDEX.md`, `API_REFERENCE.md`, `CLASS_DIAGRAM.md`, `README.md`, `index.md`, `conf.py` (config Sphinx) + `_build/` (output rendered).

### English

Initial API documentation generated for `pyarchinit` (master + Stratigraph_00001 up to tag `phase2-ai03-graphml-delegation-5.2.0-alpha`):

- 543 Python files analyzed
- 597 classes documented (5157 methods)
- 776 top-level functions
- Top-level files: `API_INDEX.md`, `API_REFERENCE.md`, `CLASS_DIAGRAM.md`, `README.md`, `index.md`, `conf.py` (Sphinx config) + `_build/` (rendered output).
