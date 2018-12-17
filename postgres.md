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