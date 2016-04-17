## scroll js

```javascript

var Scroll = function(param){
	this.config = this.initConfig(param);
	this.son = this.config.son;
	this.pap = this.config.pap;
	this.speed = this.config.speed;
	this.scrollY = 0;
	this.hover = false;
	this.dataUrl=this.config.dataUrl;
};
Scroll.prototype = {
	initConfig:function(param){
		var opt = param || {};
		var defaultConfig = {
			pap : $('#parent'),
			son : $('#son'),
			speed : 0.5
		};

		return $.extend(defaultConfig, opt);
	},
	start:function(callback){
		console.log(this.config);
		this.scrollWindow();
		this.papHover(callback);
	},
	scrollWindow:function(){
		var self = this;
		if(self.hover) return;

		self.scrollY <= this.son.height() ? self.scrollY += self.speed : self.scrollY = 0;
		self.son.css('margin-top', -self.scrollY+'px');

		setTimeout(self.scrollWindow.bind(this), 1000/60);
	},
	papHover:function(){
		var self = this;
		this.pap.on('mouseenter', function(){
			self.hover = true;
		}).on('mouseleave', function(){
			self.hover = false;
			self.scrollWindow();
		});
	},
	getdata:function(callback){
		var sn = this.son;
		var parnt = this.pap;
		$.get(this.dataUrl, function(data){
			var html = callback(data);
			sn.empty().append(html);
			parnt.append(sn.clone());
		},'jsonp');
	}
};
```

## use in html

```html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title></title>
	<style>
	.pa {
		height: 220px;
		overflow: hidden;
	}
	</style>
</head>
<body>
	<div id="parentDiv" class="pa">
		<ul id="sonDiv"></ul>
	</div>
</body>
<script type="text/javascript" src="http://forum.home.news.cn/static/zonglitiwen/js/jquery.min.js"></script>
<script type="text/javascript" src="scroll.js"></script>
<script type="text/javascript">
$(function(){
	var scl = new Scroll({
		pap:$('#parentDiv'),
		son:$('#sonDiv'),
		speed:0.5,
		dataUrl:"http://forum.home.news.cn/api/post/thread.do?tid=137095995&ps=5"
	});
	
	scl.getdata(handleData);
	scl.start();
});

function handleData(data){
	var replys = data.replys, html = '';
	for(var i = 0;i<replys.length;i++){
		html += '<li><img src="http://tpic.home.news.cn/userIcon/l/'
		+ replys[i].userName + '"/>@'
		+ replys[i].userName + '：'
		+ replys[i].content+'</li>';
	}
	return html;
}
</script>
</html>
```