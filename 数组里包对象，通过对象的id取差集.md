### 普通模式
```
let a = [   // 模拟接口存储数据
    {id: 1,point: 11},
    {id: 2,point: 12},
    {id: 3,point: 13}
]
let b = [  // 展示数量
    {id: 1,point: 0},
    {id: 2,point: 0},
    {id: 3,point: 0},
    {id: 4,point: 0},
    {id: 5,point: 0},
]

//  需求 将 a的point 展示出来，id：4，5 展示0
let c = [  // 需要的数组
    {id: 1,point: 11},
    {id: 2,point: 12},
    {id: 3,point: 13},
    {id: 4,point: 0},
    {id: 5,point: 0},
]


用es6 Object.assign 方法即可
## Object.assign(b,a)
```

### 特殊模式
```
let a = [   // 模拟接口存储数据
    {id: 1,point: 11},
    {id: 2,point: 12},
    {id: 3,point: 13}
]
let b = [  // 展示数量
    {id: 4,point: 0},
    {id: 5,point: 0},
    {id: 1,point: 0},
    {id: 2,point: 0},
    {id: 3,point: 0},
]

Object.assign(b,a) 就不好用了


写法如下
// 取差集
let arr1 = a.map(v=> v.id)
let arr2 = b.map(v=> v.id)
let arr3 = arr2.filter(v => !arr1.includes(v))

let arr4 = arr3.map(v=>{
    return b.find(vv=> v === vv.id)
})

let arr = [...a,...arr4]
console.log(arr1,arr2,arr3,arr4,arr)
```