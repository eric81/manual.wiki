//获取选中的选项

```javascript
function checkCodeAndVote(){
	checkcode(function(result){
		if (result.code == 200) {
			votethis();
		}else{
			alert(result.msg);
		}
	});
}
```