# windows10使用chrome對ios的safari進行debug
## 1. 安裝 itunes
> https://www.apple.com/itunes/

## 2. 安裝 Node.js
> https://nodejs.org/en/

## 3. 管理員身分執行 Windows PowerShell

## 4. 安裝 remotedebug-ios-webkit-adapter
```linux
npm install remotedebug-ios-webkit-adapter -g
```
回傳
```linux
PS C:\WINDOWS\system32> npm install remotedebug-ios-webkit-adapter -g
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
C:\Users\sophia8372\AppData\Roaming\npm\remotedebug_ios_webkit_adapter -> C:\Users\sophia8372\AppData\Roaming\npm\node_modules\remotedebug-ios-webkit-adapter\out\index.js
+ remotedebug-ios-webkit-adapter@0.4.2
updated 1 package in 5.689s
```

## 5. 安裝 ios-webkit-debug-proxy
ios-webkit-debug-proxy-1.8.8-win64-bin.zip
> https://github.com/google/ios-webkit-debug-proxy/releases

## 6. 新增資料夾 \vs-libimobile\ios-webkit-debug-proxy-1.8-win64-bin
到\npm\node_modules\remotedebug-ios-webkit-adapter\node_modules資料夾，新增\vs-libimobile\ios-webkit-debug-proxy-1.8-win64-bin

C:\Users\sophia8372\AppData\Roaming\npm\node_modules\remotedebug-ios-webkit-adapter\node_modules\vs-libimobile\ios-webkit-debug-proxy-1.8-win64-bin

## 7. 在 ios-webkit-debug-proxy-1.8-win64-bin 資料夾，放入第5步驟下載的壓縮檔
解開ios-webkit-debug-proxy-1.8.8-win64-bin.zip 壓縮檔，放置 ios-webkit-debug-proxy-1.8-win64-bin 資料夾

## 8. 編輯檔案iosAdapter.js
C:\Users\sophia8372\AppData\Roaming\npm\node_modules\remotedebug-ios-webkit-adapter\out\adapters\iosAdapter.js

iosAdapter.js:123
```js
// const proxy = process.env.SCOOP ?
//     path.resolve(__dirname, process.env.SCOOP + '/apps/ios-webkit-debug-proxy/current/ios_webkit_debug_proxy.exe') :
//     path.resolve(__dirname, process.env.USERPROFILE + '/scoop/apps/ios-webkit-debug-proxy/current/ios_webkit_debug_proxy.exe');
const proxy = path.resolve(__dirname, '../../node_modules/vs-libimobile/ios-webkit-debug-proxy-1.8-win64-bin/ios_webkit_debug_proxy.exe');
```

## 9. 管理員身分執行 Windows PowerShell
```linux
remotedebug_ios_webkit_adapter --port=9000
```

## 10. 允許 windows防火牆警告

## 11. 執行成功顯示
```linux
remotedebug-ios-webkit-adapter is listening on port 9000
```

## 12. 打開Chrome
- 網址輸入chrome://inspect/#devices
- 按下Configure
- 新增"localhost:9000"到列表中
- Done

## 13. 你的裝置允許信任這部電腦
你的裝置上必須要先讓safari可以debug，可以在設定->Safari->進階->允許Javascript和網頁檢閱器

## 14. 你的裝置上用safari打開須要檢測的網頁

## 15. 要檢測哪個網站，在目標下方按下inspect

> https://q10242.pixnet.net/blog/post/214919547-%E5%9C%A8windows-10-%E4%B8%8A%E9%9D%A2%E4%BD%BF%E7%94%A8chrome-%E5%B0%8Dios%E7%9A%84-safari-%E9%80%B2%E8%A1%8C%E9%99%A4
https://washamdev.com/debug-a-website-in-ios-safari-on-windows/
