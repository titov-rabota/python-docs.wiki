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

# Group  
```python
def split_by_chunks(data: list, chunk_size: int):
    for i in range(0, len(data), chunk_size):
        yield data[i:i+chunk_size]

def _groups(seq: List[str], size: int = TWITTER_REQUEST_LIMIT) -> Generator[List[str], None, None]:
    return (seq[pos:pos + size] for pos in range(0, len(seq), size))

for campaigns_ids_chunk in itertools.zip_longest(*[iter(campaigns_ids)] * MAX_CAMPAIGNS_IDS_PER_REQUEST):
    pass
```
  
# Mutable default parameters IS BAD BAD
```python
def func(d=dict()):
    ...
```

# Exceptions
`except` catches all exception (including BaseException) SystemExit and KeyboardInterrupt  
`Exception` doesn`t catch them

# Find a memory leak 
https://medium.com/nuances-of-programming/поиск-и-устранение-утечек-памяти-в-python-570d595fb0d1

# default dict 
```python
tree = lambda: defaultdict(tree)
my_dict = tree()
my_dict['a']['b']['c'] = 1
```