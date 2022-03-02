### 選擇器
* :eq(index) 選擇具有特定索引號的元素
$("ul li:eq(3)")  列表中的第四個元素（索引從 0 開始）
```js
<script>
$(document).ready(function(){
  $("p:eq(1)").css("background-color","yellow");
});
</script>
```
:gt(no)	$("ul li:gt(3)")	List elements with an index greater than 3
:lt(no)	$("ul li:lt(3)")	List elements with an index less than 3
:not(selector)	$("input:not(:empty)")	All input elements that are not empty