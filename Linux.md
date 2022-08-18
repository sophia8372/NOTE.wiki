# Command
## 查看版本號
```shell
# Ubuntu 版本
lsb_release -a

# Linux 内核版本
cat /proc/version
```

## 尋找檔案
```shell
find /APP/readyscript/pc2-template/ -name "*.php"
```

## 取得IP
```shell
ifconfig ppp0 | awk '/inet addr/{print substr($2,6)}'
```

## apt vs apt-get
### apt-get
* Advanced Package Tool，又名apt-get，是一款適用於Unix和Linux系統的應用程式管理器。

### apt
* apt 開始流行，並以某種方式取代了 apt-get <br>
* apt update 命令不僅更新儲存庫索引，還告知儲存庫中是否可用軟體以及有多少新版本可用。



***



# Command對比
> https://iter01.com/585983.html
```
apt-get	              apt	        功能
apt-get	              apt	        安裝軟體包
apt-get remove	      apt remove	刪除軟體包
apt-get remove	      apt remove	更換所有包
apt-get purge	      apt purge	        移除軟體包及配置檔案
apt-get upgrade	      apt upgrade	更新所有軟體包（自動處理依賴項）
apt-get autoremove    apt autoremove	自動刪除不需要的包
apt-get dist-upgrade  apt full-upgrade	在升級軟體包時自動處理依賴關係
apt-cache search      apt search	搜尋應用程式
apt-cache show	      apt show  	顯示裝細節
```



***



# iLightbox修正紀錄
## 切換路徑
```shell
cd /mnt/d/SOPHIA/work/'20211206 rtm-200~202'
```

## 尋找檔案
```shell
find ./*/ilightbox/src/js -name "ilightbox.js"
```

## 備份檔案
### \\; 最後確保它會單獨處理每個文件，而不是一次傳遞所有文件。
```shell
find ./*/ilightbox/src/js -name "ilightbox.js" -exec cp "{}" "{}.bak" \;
```

## 取代檔案
### cp -f [oringinal file] [new file]
```shell
find ./*/ilightbox/src/js -name "ilightbox.js" -exec cp -f ./replace/ilightbox.js "{}" \;
```

## 備份&取代檔案
```shell
find ./*/ilightbox/src/js -name "ilightbox.js" -exec cp "{}" "{}.bak" \; -exec cp -f ./replace/ilightbox.js "{}" \;
```

## 尋找字串在哪個檔案
### -n 行數 <br>
### -H 檔案名稱 <br>
### ' 單引號使用規避''\\'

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

### zoe 多行匹配 <br>
### .* 換行

            $.iLightBox(data, {
                innerToolbar: true,
                overlay: {
                    opacity: 0.85
                }
            });
            e.preventDefault();
```shell
find ./*/ui/ -name "*.php" -exec grep -nH -zoe '$.iLightBox(data, {.*innerToolbar: true,.*overlay: {.*opacity: 0.85.*}.*});.*e.preventDefault();' {} \;
```

## 大量取代
> https://blog.csdn.net/hittata/article/details/8021006?spm=1001.2101.3001.6650.4&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-4.no_search_link&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-4.no_search_link
```shell
-exec
    1.参数是一個一個傳遞的，傳遞一個參數執行一次rm
    2.文件名有空格等特殊字符也能處理

-xargs 
    1.一次將參數傳给命令，可以使用-n控制参數個數
    2.處理特殊文件名需要採用如下方式：
    find . -name "*.txt" print0 |xargs -0 rm {}
```

### -exec
```shell
find ./*/ui/ -name "cart-js.php" -exec sed -i 's/jQuery(".jackbox\[data-group\]").iLightBox({innerToolbar:true});/if($(window).width() > 980){\n        jQuery(".jackbox[data-group]").iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: 'fill'});\n    }else{\n        jQuery(".jackbox[data-group]").iLightBox({controls: { fullscreen: false }, fullViewPort: 'fill'});\n    }/g' {} +
```

### -xargs
```shell
find ./*/ui/ -name "cart-js.php" | xargs sed -i 's/jQuery(".jackbox\[data-group\]").iLightBox({innerToolbar:true});/if($(window).width() > 980){\n        jQuery(".jackbox[data-group]").iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: 'fill'});\n    }else{\n        jQuery(".jackbox[data-group]").iLightBox({controls: { fullscreen: false }, fullViewPort: 'fill'});\n    }/g'
```

## 大量備份&取代
```shell
find ./*/ui/ -name "cart-js.php" -exec cp "{}" "{}.bak" \;
```
```shell
find ./*/ui/ -name "cart-js.php" -exec sed -i 's/^[ \t]*jQuery(".jackbox\[data-group\]").iLightBox({innerToolbar:true});/if($(window).width() > 980){\n    jQuery(".jackbox[data-group]").iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: 'fill'});\n}else{\n    jQuery(".jackbox[data-group]").iLightBox({controls: { fullscreen: false }, fullViewPort: 'fill'});\n}/g' {} +
```
```shell
find ./*/ui/ -name "cart-js.php" -exec sed -i 's/^[ \t]*jQuery("a\[rel='\''"+value+"'\''\]").iLightBox({innerToolbar:true});/if($(window).width() > 980){\n    jQuery("a[rel='"+value+"']").iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: 'fill'});\n}else{\n    jQuery("a[rel='"+value+"']").iLightBox({controls: { fullscreen: false }, fullViewPort: 'fill'});\n}/g' {} +
```
```shell
find ./*/ui/ -name "cart-js.php" -exec sed -i 's/^[ \t]*jQuery(".jackbox\[data-group\]",tab).iLightBox({innerToolbar:true});/if($(window).width() > 980){\n    jQuery(".jackbox[data-group]",tab).iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: 'fill'});\n}else{\n    jQuery(".jackbox[data-group]",tab).iLightBox({controls: { fullscreen: false }, fullViewPort: 'fill'});\n}/g' {} +
```
```shell
find ./*/ui/ -name "cart-js.php" -exec sed -i 's/^[ \t]*jQuery("a\[rel='\''"+value+"'\'']",tab).iLightBox({innerToolbar:true});/if($(window).width() > 980){\n    jQuery("a[rel='"+value+"']",tab).iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: 'fill'});\n}else{\n    jQuery("a[rel='"+value+"']",tab).iLightBox({controls: { fullscreen: false }, fullViewPort: 'fill'});\n}/g' {} +
```

```php
$reps = array();
$reps['/jQuery\(".jackbox\[data-group\]"\).iLightBox\({innerToolbar:true}\);/'] = '
if($(window).width() > 980){
    jQuery(".jackbox[data-group]").iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: \'fill\'});
}else{
    jQuery(".jackbox[data-group]").iLightBox({controls: { fullscreen: false }, fullViewPort: \'fill\'});
}';
$reps['/jQuery\("a\[rel=\'"\+value\+"\'\]"\).iLightBox\({innerToolbar:true}\);/'] = '
if($(window).width() > 980){
    jQuery("a[rel=\'"+value+"\']").iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: \'fill\'});
}else{
    jQuery("a[rel=\'"+value+"\']").iLightBox({controls: { fullscreen: false }, fullViewPort: \'fill\'});
}';
$reps['/jQuery\(".jackbox\[data-group\]",tab\).iLightBox\({innerToolbar:true}\);/'] = '
if($(window).width() > 980){
    jQuery(".jackbox[data-group]",tab).iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: \'fill\'});
}else{
    jQuery(".jackbox[data-group]",tab).iLightBox({controls: { fullscreen: false }, fullViewPort: \'fill\'});
}';
$reps['/jQuery\("a\[rel=\'"\+value\+"\'\]",tab\).iLightBox\({innerToolbar:true}\);/'] = '
if($(window).width() > 980){
    jQuery("a[rel=\'"+value+"\']",tab).iLightBox({innerToolbar: true, controls: { fullscreen: true }, fullViewPort: \'fill\'});
}else{
    jQuery("a[rel=\'"+value+"\']",tab).iLightBox({controls: { fullscreen: false }, fullViewPort: \'fill\'});
}';

$reps['/\$.iLightBox\(data, {\s+innerToolbar: true,\s+overlay: {\s+opacity: 0.85\s+}\s+}\);\s+e.preventDefault\(\);/'] = '
if($(window).width() > 980){
    $.iLightBox(data, {innerToolbar: true, controls: { fullscreen: true }, fullViewPort: \'fill\'});
}else{
    $.iLightBox(data, {controls: { fullscreen: false }, fullViewPort: \'fill\'});
}
e.preventDefault();';
```