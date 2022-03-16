### 選擇器
https://www.w3schools.com/jquery/jquery_ref_selectors.asp

* :eq(index) 選擇具有特定索引號的元素
```js
<script>
$(document).ready(function(){
  $("p:eq(1)").css("background-color","yellow");  //列表中的第一個元素（索引從 0 開始）
});
</script>
```
![image](https://user-images.githubusercontent.com/20924995/156336269-c05dc046-cc79-4a38-a9e9-0dcc9a2287bf.png)

* :gt(no) 選擇索引號大於指定數字的元素

```js
<script>
$(document).ready(function(){
  $("tr:gt(3)").css("background-color", "yellow");  //列出索引大於 3 的元素
});
</script>
```
![image](https://user-images.githubusercontent.com/20924995/156336538-694a4986-c2af-42c2-8522-a0cc92cacff6.png)

* :lt(no) 選擇索引號小於指定數字的元素
```js
<script>
$(document).ready(function(){
  $("tr:lt(4)").css("background-color", "yellow");  //列出索引小於 4 的元素
});
</script>
```
![image](https://user-images.githubusercontent.com/20924995/156337231-546b89ac-07b5-4afb-a639-6a9716710592.png)


* :not(selector) 選擇除指定元素之外的所有元素
```js
<script>
$(document).ready(function(){
  $("p:not(.intro)").css("background-color", "yellow");
});
</script>
```
![image](https://user-images.githubusercontent.com/20924995/156337813-26a8f26c-17dc-4e10-b834-f4ecf843f535.png)


### jQuery 文檔操作方法
https://www.w3school.com.cn/jquery/jquery_ref_manipulation.asp

* .wrap() 將HTML結構包裝在原元素的周圍
```js
$( ".inner" ).wrap( "<div class='new'></div>" );
```
![image](https://user-images.githubusercontent.com/20924995/158506155-e7269368-142e-4502-b687-6954016330f1.png)

https://api.jquery.com/wrap/
