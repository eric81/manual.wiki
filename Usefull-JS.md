# 常用JS

1. a标签提交form表单
```javascript
<a href="javascript:document:formName.submit();">确定</a>
```
1. 按钮调用JS
<input type="button" value="button onClick="javascript:window.location.href='/oper.do?id=${id}' " >
1. jquery获取下拉框选中
$("#select  option:selected").text();   //选中的文本
$("#select").val();    //选中值