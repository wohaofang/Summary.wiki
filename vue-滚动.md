```

利用VUE写一个在控制台打印当前的scrollTop,

首先，在mounted钩子中给window添加一个滚动滚动监听事件，

mounted () {
  window.addEventListener('scroll', this.handleScroll)
},
然后在方法中，添加这个handleScroll方法
handleScroll () {
  var scrollTop = window.pageYOffset || document.documentElement.scrollTop || document.body.scrollTop
  console.log(scrollTop)
},


```

## vue 存在 @scroll="" 事件 可以进行滚动监听
```
  <div ref="course"  @scroll="handleScroll"></div>

  methods: {
    handleScroll() {
      console.log(this.$refs.course.scrollTop);
    }
  }

```

[友情链接](https://blog.csdn.net/wang1006008051/article/details/78003974)