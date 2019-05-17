Welcome to the postgresql wiki!<br>
Задача: выполнять команду Vacuum Analyze для всех таблиц указанной схемы.<br>

Использую стандартные утилиты Postgres - vacuumdb, psql.<br>
Описание vacuumdb — выполнить очистку и анализ базы данных Postgres (см. https://postgrespro.ru/docs/postgrespro/9.5/app-vacuumdb).<br>
Описание psql — интерактивный терминал PostgreSQL (см. https://postgrespro.ru/docs/postgresql/9.6/app-psql).<br>

Для оценки эфективности Vacuum использую скрипт sql:<br>
`/*Признак отработанного Vacuum. Чем меньше procent_d - тем лучше*/`<br>
`SELECT`<br>
`relname`<br>
`, n_dead_tup`<br>
`, n_live_tup`<br>
`, (100*n_dead_tup::real/coalesce(NULLIF(n_live_tup, 0), 1)::real)::real procent_d`<br>
`from pg_stat_user_tables`<br>
`WHERE relname IN (`<br>
`    SELECT`<br>
`           table_name`<br>
`    FROM information_schema.tables`<br>
`    WHERE NULL IS NULL`<br>
`      AND table_schema = 'jobs' AND table_type = 'BASE TABLE'`<br>
`    )`<br>
`ORDER BY procent_d`<br>

Скрипт RunVacuumAnalyze.cmd для запуска через cmd windows:<br>
`@echo on`<br>
`SetLocal EnableExtensions EnableDelayedExpansion`<br>
`set PgsqlBin=C:\Projects\pgsql\10\bin`<br>
`set vacuumdb=%PgsqlBin%\vacuumdb.exe`<br>
`set psql=%PgsqlBin%\psql.exe`<br>
<br>
`rem DbConnection string:`<br>
`set databaseName=TestDb-loc`<br>
`set userName=ptgres`<br>
`set PGPASSWORD=ptgres`<br>
<br>
`rem Schema.table param [jobs|public]:`<br>
`set table_schema=public`<br>
<br>
`For /F "tokens=* delims=" %%I In (' ^`<br>
`%psql% -t -c "SELECT table_name FROM information_schema.tables WHERE table_schema = '%table_schema%' AND table_type = 'BASE TABLE';" --dbname=%databaseName% --echo-queries --host=localhost --port=5432 --username=%userName% `<br>
`') Do ^`<br>
`For /f "tokens=1*" %%a in ("%%I") Do "%vacuumdb%" --echo --freeze --jobs=2 --verbose --analyze --host=localhost --port=5432 --username=%userName% --dbname=%databaseName% --table=\"%table_schema%\".\"%%a\"`<br>
