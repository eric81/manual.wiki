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

```