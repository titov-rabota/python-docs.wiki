# Code style  
https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/
  
  
# Model manager
https://docs.djangoproject.com/en/2.1/topics/db/managers/#default-managers
Лучше всегда узкаываться default_manager_name
Иначе будет использоваться первый найденный


# Model polimorphism  
https://realpython.com/modeling-polymorphism-django-python/

  
# Sort null in the end 
https://docs.djangoproject.com/en/3.1/ref/models/expressions/#using-f-to-sort-null-values  
```python
Company.objects.order_by(F('last_contacted').desc(nulls_last=True))
```

# Queryset to dict
```python
dict(Keyword.objects.filter(
    adgroup__campaign__app__customer=self.ad_account.customer,
).values_list('channel_keyword_id', 'id'))
```

# OneToMany queryset  
https://docs.djangoproject.com/en/2.2/topics/db/queries/#lookups-that-span-relationships  
Blog is a FK in Entry (Blog has many entries)
If Blog has 4 entries: 2 with headline=Lennon and 2 **other** with pub_date 2008
```python
Blog.objects.filter(entry__headline__contains='Lennon', entry__pub_date__year=2008)
# will return []
```
```python
Blog.objects.filter(entry__headline__contains='Lennon').filter(entry__pub_date__year=2008)
# will return [Blog]
```
```python
Blog.objects.exclude(
    entry__headline__contains='Lennon',
    entry__pub_date__year=2008,
)
# will exclude our blog
```
```python
Blog.objects.exclude(
    entry__in=Entry.objects.filter(
        headline__contains='Lennon',
        pub_date__year=2008,
    ),
)
# will **not** exclude blog, because there are no entries with both condition
```

# Update model fields  
1. Добавить миграцией новые поля, переключить код на работу с новыми полями, убрать все прямые обращения к старым полям. Залить на прод. Пожить день.
2. Проверить что в старые поля за это время не попадали новые данные а старые данные в старых полях не изменялись относительно новых полей.
3. Убрать из модели старые поля, сделать миграцию и замокать её, чтобы при деплое она применилась но по факту столбцы в БД остались. Пример есть в 0583_remove_connectedchannel_sms_code миграции
```python
class Migration(migrations.Migration):
    dependencies = [
        ('core', '0582_auto_20181206_1602'),
    ]

    operations = [
        migrations.RemoveField(
            model_name='connectedchannel',
            name='sms_code',
        ),
    ]

    def apply(self, project_state, schema_editor, collect_sql=False):
        return project_state.clone()

    def unapply(self, project_state, schema_editor, collect_sql=False):
        return project_state.clone()
```
4. Залить на прод, пожить день
5. Сделать raw миграцию которая удаляет старые колонки из БД.


# Queryset  
## iterator()
Вместо all() для работы с большими выборками лучше использовать iterator()
https://app.asana.com/0/983980156954936/984841705084635
Но нужно учесть, что при этом не работает prefetch_related()
https://github.com/django-import-export/django-import-export/issues/774#issue-318027752

## prefetch_related  
К prefetch объектам стоит обращаться по индексу, иначе будет выполнен sql запрос  
```python
user = User.objects.prefetch_related('pages').get(id=1)
first_page = user.pages.all()[0]
```

Иногда prefetch_related может помочь в экономии места, если использовать его вместо select_related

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

## Async jobs in transaction problem  
```python
task = Task.objects.create(url=form.cleaned_data['url'])
transaction.on_commit(lambda: get_url_length.delay(task.id))
```
https://spapas.github.io/2019/02/25/django-fix-async-db/  
  
  
## F() assignments persist after Model.save()  
https://docs.djangoproject.com/en/2.0/ref/models/expressions/#f-assignments-persist-after-model-save  
```python
reporter = Reporters.objects.get(name='Tintin')
reporter.stories_filed = F('stories_filed') + 1
reporter.save()

reporter.name = 'Tintin Jr.'
reporter.save()
```
**stories_filed** will be updated twice in this case. If it’s initially **1**, the final value will be **3**.