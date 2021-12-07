### 查看版本號
```shell
#Ubuntu 版本
lsb_release -a

#Linux 内核版本
cat /proc/version
```

### 尋找檔案
```shell
find /APP/readyscript/pc2-template/ -name "*.php"
```

### 取得IP
```shell
ifconfig ppp0 | awk '/inet addr/{print substr($2,6)}'
```

### iLightbox
* 切換路徑
```shell
cd /mnt/d/SOPHIA/work/'20211206 rtm-200~202'
```
* 尋找檔案
```shell
find ./*/ilightbox/src/js -name "ilightbox.js"
```
* 備份檔案
> \\; 最後確保它會單獨處理每個文件，而不是一次傳遞所有文件。
```shell
find ./*/ilightbox/src/js -name "ilightbox.js" -exec cp "{}" "{}.bak" \;
```
* 取代檔案
> cp -f [oringinal file] [new file]
```shell
find ./*/ilightbox/src/js -name "ilightbox.js" -exec cp -f ./replace/ilightbox.js "{}" \;
```
* 備份&取代檔案
```shell
find ./*/ilightbox/src/js -name "ilightbox.js" -exec cp "{}" "{}.bak" \; -exec cp -f ./replace/ilightbox.js "{}" \;
```
* 尋找字串在哪個檔案

-n 行數

-H 檔案名稱

' 單引號使用規避''\\'


jQuery(".jackbox[data-group]").iLightBox({innerToolbar:true});
```shell
find ./*/ui/ -name "*.php" -exec grep -nH 'jQuery(".jackbox\[data-group\]").iLightBox({innerToolbar:true});' {} \;
```
jQuery("a[rel='"+value+"']").iLightBox({innerToolbar:true});
```shell
find ./*/ui/ -name "*.php" -exec grep -nH 'jQuery("a\[rel='\''"+value+"'\''\]").iLightBox({innerToolbar:true});' {} \;
```
jQuery(".jackbox[data-group]",tab).iLightBox({innerToolbar:true});
```shell
find ./*/ui/ -name "*.php" -exec grep -nH 'jQuery(".jackbox\[data-group\]",tab).iLightBox({innerToolbar:true});' {} \;
```
jQuery("a[rel='"+value+"']",tab).iLightBox({innerToolbar:true});
```shell
find ./*/ui/ -name "*.php" -exec grep -nH 'jQuery("a\[rel='\''"+value+"'\'']",tab).iLightBox({innerToolbar:true});' {} \;
```
-zoe 多行匹配

.* 換行

            $.iLightBox(data, {
                innerToolbar: true,
                overlay: {
                    opacity: 0.85
                }
            });
            e.preventDefault();
```shell
find ./*/ui/ -name "*.php" -exec grep -nH -zoe '$.iox(data, {.*innerToolbar: true,.*overlay: {.*opacity: 0.85.*}.*});.*e.preventDefault();' {} \;
```