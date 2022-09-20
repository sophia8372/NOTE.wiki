# Javascript 工具
## animista JS動畫
> https://animista.net/

![image](https://user-images.githubusercontent.com/20924995/178662660-b883a1fc-3c72-4a57-830a-c32b0d63835b.png)

## unminify 壓縮用於對 JavaScript、CSS、HTML、XML和JSON代碼進行解壓縮
> https://unminify.com/

![image](https://user-images.githubusercontent.com/20924995/178668672-858af7d2-7af6-4c0a-9824-ddfa77375ae3.png)

# console.log除錯
```javascript
const name = 'sophia'
const age = 28
const job = 'Front end development engineer'
const hobbies = 'read, write article'

console.log(name, age, job, hobbies)
// sophia 28 Front end development engineer read, write article

console.log({ name, age, job, hobbies })
// {name: 'sophia', age: '28', job: 'Front end development engineer', hobbies: 'read, write article'}

console.log('hello %csophia', 'color: blue; font-size: 30px;')
// sophia為藍色字、字型大小為30px

console.warn()
console.error()

**計算程序執行時間
- 基本
let startTime = Date.now()
let count = 0
for (let i = 0; i < 1000000000; i++) {
  count++
}
console.log(Date.now() - startTime)

- 使用console.time()、console.timeEnd()
let count = 0
console.time()
for (let i = 0; i < 1000000000; i++) {
  count++
}
console.timeEnd()
```

console.table()