# JSONB
```sql
SELECT id, v."SKU"
FROM 
  listings, 
  jsonb_to_recordset(
    CASE jsonb_typeof(raw->'Variations'->'Variation')
    WHEN 'array' THEN raw->'Variations'->'Variation'
    ELSE jsonb_build_array(raw->'Variations'->'Variation')
    END
  ) AS v("SKU" varchar)
WHERE raw IS NOT NULL 
  AND raw->'Variations'->'Variation' IS NOT NULL
```


# Оптимизация запросов (id сущностей)  
Мы не оптимально указываем поля для группировки.  
А точнее - ID сущностей.

Пример запроса:
```sql
SELECT
    "stats_general"."app_id",
    "stats_general"."date",
    "core_app"."name",
    "core_app"."platform",
    coalesce(sum("stats_general"."budget_spend"), 0.0) AS "budget_spend"
FROM
    "stats_general"
INNER JOIN "core_app" ON ("stats_general"."app_id" = "core_app"."id")
WHERE ("stats_general"."customer_id" = 481
    AND "stats_general"."has_partition" = TRUE
    AND "stats_general"."date" >= '2018-12-01'::date
    AND "stats_general"."date" <= '2018-12-31'::date)
GROUP BY
    "stats_general"."app_id",
    "stats_general"."date",
    "core_app"."name",
    "core_app"."platform"
ORDER BY
    "stats_general"."date" ASC;
```

В нем мы запрашиваем поле "stats_general"."app_id" и по нему делаем группировку.
Если заменить "stats_general"."app_id" на "core_app"."id", то Postgres сможет исключить поля "core_app"."name" и "core_app"."platform" из GROUP BY и эффективнее выполнить запрос.
Можете проверить сами.  
  
  
# Импорт дампа 
```bash
su postgres 
createuser username -P 
dropdb database 
createdb database -O user 
psql database -f dump.sql
PGPASSWORD=qwertgn1 pg_restore -h localhost -U rent -d rent --clean /tmp/dump.dump
```  
  
  
# Экспорт дампа  
```bash
# db to sql
pg_dump -f dump.sql -Ox database
# table to sql
pg_dump -f dump.sql -t table -Ox database
# dump
PGPASSWORD=qwertgn1 pg_dump rent -h localhost -U rent -f ./dump.dump -F c
# dump all
 pg_dumpall -f dump.sql
# csv
su postgres
psql hotzip
COPY (SELECT * FROM users_owner AS uo LEFT JOIN auth_user AS au ON uo.user_id=au.id) TO '/tmp/owners.csv' DELIMITER ',' CSV HEADER;
```
  
  
# Индекс для nullable поля  
```sql
create unique index stats_subpublisher_general_unique
on stats_subpublisher_general (date, campaign_id, coalesce(adgroup_id, -1), country, subpublisher_id);
```