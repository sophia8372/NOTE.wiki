# CSS4偽類選擇器
## focus vs focus-visible
### 當“:focus-visible”匹配時，用戶代理應該刪除“:focus”樣式 (Safari 不支援 “:focus-visible” )
```css
input:focus {
  outline: 1px solid red;
  outline-offset: 0.5em;
}

input:focus-visible {
  outline: 1px solid transparent;
  border-color: red;
}
```

## any-link vs a
### “:any-link”作為選擇器將勝過“a”
```css
:any-link {
  color: greenyellow;
  text-decoration: none;
}
```

## accent-color 用戶界面控件設置
### input checkbox.radio.range顏色
```css
accent-color: #74992e;
```
> https://developer.mozilla.org/en-US/docs/Web/CSS/accent-color

## @supports 特定瀏覽器支援
```css
@supports (display: grid) {
  div {
    display: grid;
  }
}

@supports not (display: grid) {
  div {
    float: right;
  }
}
```
> https://developer.mozilla.org/en-US/docs/Web/CSS/@supports


***


# CSS工具
## grabient漸層
> https://www.grabient.com/

![image](https://user-images.githubusercontent.com/20924995/185278251-92dc948c-76a4-4e65-ba96-fff2377a917f.png)

# @media
## prefers-color-scheme
CSS 媒體特性用於檢測用戶是否有將系統的主題色設置為亮色或者暗色。
```css
/* default, light mode styling */
.element {
  background-color: #fff;
  color: #000;
}

/* if user switches the system settings to dark mode */
/* this media query will be applied */
@media (prefers-color-scheme: dark) {
  .element {
    background-color: #000;
    color: #fff;
  }
}
```
> https://hackmd.io/@ouob/SJG_MCcat