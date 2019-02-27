# String format  
```python
map('{{}}@{}'.format(job_info.account.id).format, job_info.campaign_ids)
```

# Find chars in string  
```python
if not set('<>').issubset(string)
```

# GroupBy
```python
for channel, ccs in groupby(ccs, lambda cc: cc.channel):
    ...
```

# Mutable default parameters IS BAD BAD
```python
def func(d=dict()):
    ...
```

# Exceptions
`except` catches all exception (including BaseException) SystemExit and KeyboardInterrupt  
`Exception` doesn`t catch them