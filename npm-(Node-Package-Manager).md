### npm (全稱 Node Package Manager，即「node包管理器」) 是Node.js預設的、用JavaScript編寫的軟體套件管理系統。

### npm ci 與 npm install 差異

* npm install (同 npm i)

`安裝速度: 比 npm ci 慢`

`執行完畢: 產生 node_modules、package-lock.json 檔案`

`偷偷幫你更新一些地方，這時候你會發現 package-lock.json 也會跟著莫名其妙更新`


* npm ci (主要用於自動化部屬(CI/CD)或者是測試環境)

`安裝速度: 比 npm install 快`

`執行: 會針對 package-lock.json 來還原套件，請注意並不是針對 package.json (必須有 package-lock.json or npm-shrinkwrap.json)`

`只能一次還原整個套件，無法單一還原`

 `永遠不會更新 package.json，所以安裝的版本基本上是鎖定的`

資料來源: https://hsiangfeng.github.io/nodejs/20211027/1827968017/