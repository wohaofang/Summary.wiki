### html

<input type="text" placeholder="联系人的手机号/QQ/微信" v-model="contact" class="ipt" **@blur='done'**/>

### js
    done() {
       document.body.scrollTop = document.body.scrollHeight;
    }

*这样在 **失去焦点** 的时候触发 **done方法** 页面滚动下 就好了