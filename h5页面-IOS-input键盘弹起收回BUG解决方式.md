```
<input class="ipt" @focus="focus" @blur='done' type="text" placeholder="请输入名字" v-model="addressDetail.userName">

  methods: {
    focus() {
      document.body.scrollTop = 0;
      
    },
    done() {
      document.body.scrollTop = document.body.scrollHeight;
      
    },
}

// 获得焦点时让页面滚动0
// 失去焦点时让页面滚动当前页面高度
```