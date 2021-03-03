# Rebase  
```
git checkout feature_branch  
git reset first_branch_commit  
git commit --amend  
git rebase master
git push -f
```

# Rebase alternative  
Срабатывает не всегда, возможно будет лучше использовать первый вариант
```
git rebase -X ours -i master
```
