### 查看當前帳戶
```commond
git config user.name
git config user.email
```

### 切換帳戶
```commond
git config --global user.name "Your_username"
git config --global user.email "Your_email"
```

### [下載遠端儲存庫至本地端]
```cmd
git clone git@gitlab.com:{名稱}/{專案}.git
```

### [pull下載版本]
```cmd
git fetch --all
git reset --hard origin/{master/分支}
git pull origin {master/分支}
```

### [update程式碼]

### [push上傳版本]
```cmd
git checkout {master/分支} //切換
git add -A
git commit -m  'description...'
git push origin {master/分支}
```

### [{分支}合併到master(主支)]
```cmd
git checkout {分支}
git pull
git checkout master
git merge {分支}
git push
```

### [push強制上傳] (版本不同)
```cmd
git push -f origin master //強制上傳主支
```