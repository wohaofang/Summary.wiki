如何获得上传文件中的具体内容
```
 <input type='file' accept='text/plain' onchange='openFile(event)'>

<script>
var openFile = function(event) {
    var input = event.target;

    var reader = new FileReader();
    reader.onload = function(){
        var text = reader.result;
        console.log(reader.result);   // 显示内容
    };
    reader.readAsText(input.files[0]);
};
<／script>

```
使用fileReader 的这个新增的用法

**可以得到inpt file 中文件的内容**
