#前言
> 

#程式碼
```
//a = 代表有附加動畫的元素目前完整出現在可視畫面裡的高度 
//b = 表示整份文件現在出現的高度
//a<b 的意思是當滾輪滾到某附加動畫元素完整出現在可視畫面時會執行效果
window.parallaxBrowser = function () {
	slides = $('.slide').children().fadeTo(0, 0);
	$(window).scroll(function(d,h) {
		slides.each(function(i) {
			a = $(this).offset().top + $(this).height() - 10;
			b = $(window).scrollTop() + $(window).height();
			if (a < b) { 
				$(this).show();
				$(this).addClass('animated');
			}
		});
	});		
};
```
#練習

* [一直點還會壞掉＝＝是keyframe設計有問題？js是無問題](http://codepen.io/dreamline2/pen/zreup)
* [如何用keyframe製作動畫](http://codepen.io/dreamline2/pen/wbqCs)
幾個要點
1. 使用class去定義animate-name，直接加在需要的元素上
2. 使用開關class去當作事件觸發與關閉，好處是動畫與邏輯分開，css3負責動畫，js負責控制動畫進入點




#參考資料
* [glifo](http://glifo.uiparade.com/)
* [offset()](http://api.jquery.com/offset/)