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

## 創建資料夾
```shell
mkdir [directories]

mkdir folder1 folder2 folder3
ls
folder1 folder2 folder3
```

## 編輯檔案
```shell
touch filename
```

CTRL+D save&exit

:wq exit 離開編輯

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
> https://iter01.com/585983.html


***


# curl 指令用法
## 取得網頁內容，螢幕輸出
```cmd
$ curl http://www.linuxidc.com
```

## -o: 取得網頁內容，檔案輸出
```cmd
$ curl -o page.html http://www.linuxidc.com
```

## -x: 指定 http 使用的 proxy
```cmd
$ curl -x 123.45.67.89:1080 -o page.html http://www.linuxidc.com
```

## -D: 把 http response 裡面的 cookie 資訊另存新檔
```cmd
$ curl -x 123.45.67.89:1080 -o page.html -D cookie0001.txt http://www.linuxidc.com
```

## -b: 把 cookie 資訊加到 http request 裡
```cmd
$ curl -x 123.45.67.89:1080 -o page1.html -D cookie0002.txt -b cookie0001.txt http://www.linuxidc.com
```

## -A: 設定瀏覽器資訊
```cmd
# Windows 2000上的 IE6.0
$ curl -A "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.0)" -x 123.45.67.89:1080 -o page.html -D cookie0001.txt http://www.linuxidc.com

# Linux Netscape 4.73
$ curl -A "Mozilla/4.73 [en] (X11; U; Linux 2.2; 15 i686" -x 123.45.67.89:1080 -o page.html -D cookie0001.txt http://www.linuxidc.com
```

## -e: 設定 referrer
另外一個伺服器端常用的限制方法，就是檢查 http 訪問的 referer。比如你先訪問首頁，再訪問裡面所指定的下載頁，這第二次訪問的 referer 位址就是第一次訪問成功後的頁面位址。這樣，伺服器端只要發現對下載頁面某次訪問的 referer 位址不是首頁的位址，就可以斷定那是個盜連了
```cmd
$ curl -A "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.0)" -x 123.45.67.89:1080 -e "mail.linuxidc.com" -o page.html -D cookie0001.txt http://www.linuxidc.com
```

## -O: 使用伺服器上的檔案名，存在本地
```cmd
$ curl -O http://cgi2.tky.3web.ne.jp/~zzh/screen1.JPG
```

## 可使用 Regular Expression 抓取所有 match 的檔案，指定 match 的群組內容為新檔名
```cmd
$ curl -O http://cgi2.tky.3web.ne.jp/~zzh/screen[1-10].JPG
$ curl -o #2-#1.jpg http://cgi2.tky.3web.ne.jp/~{zzh,nick}/[001-201].JPG
# 原來： ~zzh/001.JPG -> 下載後：001-zzh.JPG
# 原來： ~nick/001.JPG -> 下載後：001-nick.JPG
```

## -c: 續傳 (只能用在原本是 curl 傳輸的檔案)
```cmd
$ curl -c -O http://cgi2.tky.3wb.ne.jp/~zzh/screen1.JPG
```

## -r: 分塊下載
```cmd
$ curl -r 0-10240 -o "zhao.part1" http:/cgi2.tky.3web.ne.jp/~zzh/zhao1.mp3 &\
$ curl -r 10241-20480 -o "zhao.part1" http:/cgi2.tky.3web.ne.jp/~zzh/zhao1.mp3 &\
$ curl -r 20481-40960 -o "zhao.part1" http:/cgi2.tky.3web.ne.jp/~zzh/zhao1.mp3 &\
$ curl -r 40961- -o "zhao.part1" http:/cgi2.tky.3web.ne.jp/~zzh/zhao1.mp3
# Linux用 cat zhao.part* > zhao.mp3合併
# Windows用copy /b 合併
```

## -u: 指定 FTP 帳號密碼
```cmd
$ curl -u name:passwd ftp://ip:port/path/file
$ curl ftp://name:passwd@ip:port/path/file
```

## -T: 上傳檔案
```cmd
$ curl -T localfile -u name:passwd ftp://upload_site:port/path/
$ curl -T localfile http://cgi2.tky.3web.ne.jp/~zzh/abc.cgi
# (注意這時候使用的協定是 HTTP 的 PUT method)
```

## Http GET 與 POST 模式
```cmd
# GET 模式什麼 option 都不用，只需要把變數寫在 url 裡面就可以了比如：
$ curl http://www.linuxidc.com/login.cgi?user=nickwolfe&password=12345

# 而 POST 模式的 option 則是 -d
$ curl -d "user=nickwolfe&password=12345" http://www.linuxidc.com/login.cgi

# 到底該用 GET 模式還是 POST 模式，要看對面伺服器的程式設定。比如 POST 模式下的文件上傳
<form action="http://cgi2.tky.3web.ne.jp/~zzh/up_file.cgi" enctype="multipar/form-data" method="POST">
<input name="upload" type="file"/>
<input name="nick" type="submit" value="go"/></form>

# 這樣一個 HTTP 表單，我們要用 curl 進行模擬，就該是這樣的語法：
$ curl -F upload=@localfile -F nick=go http://cgi2.tky.3web.ne.jp/~zzh/up_file.cgi
```

## https 使用本地認證
```cmd
$ curl -E localcert.pem https://remote_server
```

## 通過 dict 協定去查字典
```cmd
$ curl dict://dict.org/d:computer
```

> http://evelynnote.blogspot.com/2011/03/curl.html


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

## 出現Err:1 http://security.ubuntu.com/ubuntu focal-updates/universe amd64 libpython2.7-minimal amd64 2.7.18-1~20.04.1  404  Not Found
```sql
sudo apt-get update
```

## 使用pip來管理Python的庫和依賴
```sql
sudo apt install python3-pip
```

## 新增檔案
```sql
vim /home/sophia/.config/chatblade/translate_en_fr.yaml
```
點擊i 編輯貼上，再按Esc，打:wq 存檔

##
```bash
#查看當下子目錄
ls
#查看隱藏文件 (當前目錄中包含以 "." 開頭的隱藏文件或子目錄，則 "ls" 命令默認不會顯示它們)
ls -la
```