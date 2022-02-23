### How can i write to the console in php
```php
echo "<script>console.log('Debug Objects: " . $output . "' );</script>"`
```

### array_column 返回輸入數組中單列的值 (取得陣列指定key)
```php
$records = array(
    array(
        'id' => 2135,
        'first_name' => 'John',
        'last_name' => 'Doe',
    ),
    array(
        'id' => 3245,
        'first_name' => 'Sally',
        'last_name' => 'Smith',
    ),
    array(
        'id' => 5342,
        'first_name' => 'Jane',
        'last_name' => 'Jones',
    ),
    array(
        'id' => 5623,
        'first_name' => 'Peter',
        'last_name' => 'Doe',
    )
);
 
$first_names = array_column($records, 'first_name');
print_r($first_names);
```
Output will be:
```php
Array
(
    [0] => John
    [1] => Sally
    [2] => Jane
    [3] => Peter
)
```
https://www.php.net/manual/en/function.array-column.php

### array_diff 計算數組的差異 (陣列比較不相等value vs array_intersect)
```php
$array1 = array("a" => "green", "red", "blue", "red");
$array2 = array("b" => "green", "yellow", "red");
$result = array_diff($array1, $array2);

print_r($result);
```
Output will be:
```php
Array
(
    [1] => blue
)
```

### array_intersect 計算數組的交集 (陣列比較相等value vs array_diff)
```php
$array1 = array("a" => "green", "red", "blue");
$array2 = array("b" => "green", "yellow", "red");
$result = array_intersect($array1, $array2);
```
Output will be:
```php
Array
(
    [a] => green
    [0] => red
)
```
https://www.php.net/manual/en/function.array-intersect.php

### preg_filter 執行正則表達式搜索和替換 (陣列統一加上文字)
```php
$myarray = array("test", "test2", "test3");    
$prefixed_array = preg_filter('/^/', 'prefix_', $myarray);
```
Output will be:
```php
Array
( 
    [0] => prefix_test
    [1] => prefix_test2
    [2] => prefix_test3
) 
```
https://stackoverflow.com/questions/4535846/php-adding-prefix-strings-to-array-values

https://www.php.net/manual/en/function.preg-filter.php

### array_walk 提供的函數應用於數組的每個成員 (陣列統一加上文字)
```php
$fruits = array("d" => "lemon", "a" => "orange", "b" => "banana", "c" => "apple");

function test_alter(&$item1, $key, $prefix)
{
    $item1 = "$prefix: $item1";
}

function test_print($item2, $key)
{
    echo "$key. $item2\n";
}

echo "Before ...:\n";
array_walk($fruits, 'test_print');

array_walk($fruits, 'test_alter', 'fruit');
echo "... and after:\n";

array_walk($fruits, 'test_print');
```
Output will be:
```php
Before ...:
d. lemon
a. orange
b. banana
c. apple
... and after:
d. fruit: lemon
a. fruit: orange
b. fruit: banana
c. fruit: apple
```
https://www.php.net/manual/en/function.array-walk.php