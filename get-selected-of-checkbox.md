//获取选中的投票选项
```javascript function getOptions(){
	var options = "";
    var r = document.getElementsByName("cbx1");  
    for(var i=0; i<r.length; i++){
    	if(r[i].checked){
    		options = options + r[i].value + ","
    	}
    }
    
    return options;
}
```