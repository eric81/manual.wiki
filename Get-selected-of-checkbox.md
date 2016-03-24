# 获取checkbox中被选中的选项

## javascript方式

```javascript
function checkVote(){
	var selected = [];
    var r = document.getElementsByName("v<%=iVoteID%>");
    var k = 0;
    for(var i=0; i<r.length; i++){
    	if(r[i].checked){
    		selected[k] = r[i];
    		k++;
    	}
    }
    alert(selected.length);
    if(selected.length == 0){
       alert("请选择投票!");
       return false;
    }else{
    	alert(selected[0].value);
    }
    
    return true;
}
```

## jquery方式
```javascript
	function check() {
		var chk_value1 = [];
		$('input[name="cbx1"]:checked').each(function() {
			chk_value1.push($(this).val());
		});
		if (chk_value1.length != 20) {
			outAlert("选择数必须为20个；目前已选择 " + chk_value1.length + " 个");
			return false;
		}
	}
```