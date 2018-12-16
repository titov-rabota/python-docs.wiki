# Queryset  
## prefetch_related  
К prefetch объектам стоит обращаться по индексу, иначе будет выполнен sql запрос  
```python
user = User.objects.prefetch_related('pages').get(id=1)
first_page = user.pages.all()[0]
```

## Func substring
```python
HierarchicalLogNode.objects.filter(
    sync_job__isnull=True, tag__contains='syncjob', level=0,
).annotate(
    job_id=Cast(Func(
        F('tag'),
        Value('([0-9]+)'),
        function='substring',
    ), output_field=IntegerField())
).filter(
    job_id__in=sync_jobs_existed_ids
).update(
    sync_job_id=F('job_id')
)
```

## Func regexp_replace
```python
qs.annotate(
    cleaned_name=Func(
        F('campaign_match__name'),
        Value(CampaignWorkflowSnapshotItemFilterForm.VOODOO_CLEANUP_REGEX), Value(''),
        function='regexp_replace',
    )
)
```
## Func replace