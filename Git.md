# 帳戶
## 查看當前帳戶
```commond
git config user.name
git config user.email
```

## 切換帳戶
```commond
git config --global user.name "{username}"
git config --global user.email "{email}"
```


***


# 下載&上傳
## 下載遠端儲存庫至本地端
```cmd
git clone git@gitlab.com:{名稱}/{專案}.git
```

## 下載版本
```cmd
git fetch --all
git reset --hard origin/{master/分支}
git pull origin {master/分支}
```

## 更新程式碼

## 上傳版本
```cmd
git add -A
git commit -m  'description...'
git push origin {master/分支}
```

## 強制上傳 (若版本不同)
```cmd
git push -f origin {master/分支} //強制上傳主支/分支
```


***


# 切換&合併
## 切換分支
```cmd 
git checkout {master/分支}
```

## 分支合併到主支
```cmd
git checkout {分支}
git pull
git checkout master //主支
git merge {分支}
git push
```