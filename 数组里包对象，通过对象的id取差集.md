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
## # Object.assign(b,a)
```