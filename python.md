# SOLID  
https://gist.github.com/pavel-loginov-dev/8f3ef63e265c15763d169eff4627265d
  
  
# Mock  
[Mock Cookbook](https://chase-seibert.github.io/blog/2015/06/25/python-mocking-cookbook.html)

# Usage of binary search  
```python
def grade(score, breakpoints=[60, 70, 80, 90], grades='FDCBA'):
    i = bisect(breakpoints, score)
    return grades[i]
```
  
# Memory  
https://www.youtube.com/watch?v=D0vbuIDOV4c&list=PLRdS-n5seLRrcQgUdFr0OG_XP-ZU7FcPS&index=5&t=1635s

# String format  
```python
map('{{}}@{}'.format(job_info.account.id).format, job_info.campaign_ids)
```

# Unpack dict item  
```python
platform, store_url = tuple(*app['object_store_urls'].items())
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

objs = (Entry(headline='Test %s' % i) for i in range(1000))
while True:
    batch = list(islice(objs, batch_size))
    if not batch:
        break
    Entry.objects.bulk_create(batch, batch_size)
```

https://nbviewer.jupyter.org/gist/vchaptsev/54f4c0db62f6bd742d0f2f2e9a9a9243
```python
def chunker(seq, size):
    if not seq:
        return [[]]
    return (islice(seq, pos, pos + size) for pos in range(0, len(seq), size))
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

# Default dict as a tree
```python
tree = lambda: defaultdict(tree)
my_dict = tree()
my_dict['a']['b']['c'] = 1
```
 
# Default dict values 
```python
zero_fields = ('field1', 'field2', 'field3',)
d = {
    **old_dict,
    **dict.fromkeys(zero_fields, 0),
}
```  
  
# BFS  
```python
class Workflow1:
    dependant_workflows = []


class Workflow2:
    dependant_workflows = [Workflow1]


class Workflow3:
    dependant_workflows = [Workflow2]


class Workflow:
    dependant_workflows = [Workflow1, Workflow2, Workflow3]

    @classmethod
    def bfs(cls):
        q, p = [cls], {cls}
        return tuple(
            [p.add(a) or q.append(a) for a in v.dependant_workflows if a not in p] + [0] and v for v in q
        )
```  
  
  
# Assert usage  
For inner self-check only. We should use if-else if we want to check for recoverable errors (such as File not found). Don't use for data validation, because assertions can be disabled via ENV.
```python
def apply_discount(product, discount):
  price = product['price'] * discount
  assert 0 <= price <= product['price']
  return price
```