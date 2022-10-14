# Array Functions
## current 返回陣列第一個
```php
$transport = array('foot', 'bike', 'car', 'plane');
$mode = current($transport); // $mode = 'foot';
```

## array_column 返回輸入數組中單列的值 (取得陣列指定key)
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
> https://www.php.net/manual/en/function.array-column.php

## array_diff 計算數組的差異 (陣列比較不相等value vs array_intersect)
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

## array_intersect 計算數組的交集 (陣列比較相等value vs array_diff)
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
> https://www.php.net/manual/en/function.array-intersect.php

## array_walk 提供的函數應用於數組的每個成員 (陣列統一加上文字)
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
> https://www.php.net/manual/en/function.array-walk.php


***


# Misc. Functions
## define vs constant()
### define - 定義一個命名常量,檢查給定的命名常量是否存在
* define(string $constant_name, mixed $value, bool $case_insensitive = false): bool
### constant() - 返回一個常量的值
* constant(string $name): mixed
```php
define("CONSTANT", "Hello world.");
echo CONSTANT; // outputs "Hello world."
echo Constant; // outputs "Constant" and issues a notice.

// Works as of PHP 7
define('ANIMALS', array(
    'dog',
    'cat',
    'bird'
));
echo ANIMALS[1]; // outputs "cat"

var_dump(defined('__LINE__'));  // bool(false)
var_dump(define('__LINE__', 'test'));  // bool(true)
var_dump(constant('__LINE__'));  // string(4) "test" 
var_dump(__LINE__);  // int(5)
```
> https://www.php.net/manual/en/function.define.php


***


# Ctype Functions
## ctype_digit 檢查數字字符
```php
$numeric_string = '42';
$integer        = 42;

ctype_digit($numeric_string);  // true
ctype_digit($integer);         // false (ASCII 42 is the * character)
```


***


# PCRE Functions
> https://www.php.net/manual/en/function.preg-filter.php

## preg_filter 執行正則表達式搜索和替換 (陣列統一加上文字)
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
> https://stackoverflow.com/questions/4535846/php-adding-prefix-strings-to-array-values


***


# PDO — The PDO class
> https://www.php.net/manual/en/book.pdo.php

## 使用PDO連資料庫遇到的query()、fatch()、fetchAll
### 每使用一次 fetchAll() 或 fetch() 之前，一定要先 query() 。
```php
try
{
    // 連接資訊 
    $pdo      = new PDO("mysql:host=localhost;dbname=ci_jsn", 'root', '');
    $pdo->query("set names utf8");
    $sql      = "select * from member limit 2";
    
    // 運行 SQL
    $query    = $pdo->query($sql);
    $datalist = $query->fetchAll();
 
    //第一次輸出
    foreach ($datalist as $datainfo)
    {
        echo $datainfo['id'] . "<br>";
    }
    
    //第二次輸出
    foreach ($datalist as $datainfo)
    {
        echo $datainfo['id'] . "<br>";
    }
 
}
catch(Exception $e)
{
    // 發生錯誤會顯示
    echo $e->getMessage();
}
```
> http://jsnwork.kiiuo.com/archives/921/php-%E4%BD%BF%E7%94%A8pdo%E9%80%A3%E8%B3%87%E6%96%99%E5%BA%AB%E9%81%87%E5%88%B0%E7%9A%84query%E3%80%81fatch%E3%80%81fetchall%E7%9A%84%E5%95%8F%E9%A1%8C-2/


***


# How can i write to the console in php
```php
echo "<script>console.log('Debug Objects: " . $output . "' );</script>"
```


***

# 引入其它檔案
## include
使用 include 載入檔案時，如果發生找不到檔案的情況，會觸發 Warning 錯誤
## require
PHP 會在 require 引入後重新編譯，而將被引入檔的內容也會引入至要求引入的檔案。
## include_once 與 require_once
如果在後面加上 _once 字符，則會在引入前先檢查是否有在其它地方載入了同樣的檔案，如果有就不會再次載入。
## 動態內容適合使用 include、靜態內容則適合使用 require
> https://guiblogs.com/php-include-require/