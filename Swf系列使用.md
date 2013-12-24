SWFObject確實讓Flash置入網頁的程式碼減少很多，而且在全螢幕Flash的時候不會產生討厭的視窗捲軸！可是，相反的，它在這個時候就缺少了一個看似不起眼、但卻也仍有其必要性的功能：視窗捲軸！

說來還真矛盾，我們不就希望不要有視窗捲軸嗎？考慮底下的情形：
假設我們的「全螢幕Flash(Fullscreen Flash)」的最佳顯示區域是寬1000px、高650px，它在螢幕解析度為800x600像素的電腦觀看時(或者你的瀏覽器畫面小於1000x650像素時)，因為SWFObject的關係，你的瀏覽器不會出現垂直或水平的視窗捲軸！換言之，你很可能沒辦法看見周圍被切掉的地方！

好在SWFFit提供了一個相當友善的解決方式！讓瀏覽器會自動出現垂直或水平捲軸的功能(讓你看見看不見的地方！)！不過它必須配合SWFObject才能實現這個功能。

SWFFit說明如下：

首先載入SWFFit這支js(放在載入SWFObject的js底下)：
<script type="text/javascript" src="js/swffit.js"></script>

接著在設定適當的參數，讓SWFFit知道它該怎麼做(也可以直接加到SWFObject的參數設定後面)：
<script type="text/javascript">
  swffit.fit('myFlash',1000,650,2000,1300, true, true);
</script>

SWFFit的編寫同樣的規則可循：swffit.fit('Flash的id名稱',Flash顯示的最小寬度,最小高度,最大寬度,最大高度, 是否水平置中, 是否垂直置中);。

參考的完整程式碼如下：
```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en">
<head>
<title>Fullscreen Flash via SWFObject and SWFFit</title>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<script type="text/javascript" src="js/swfobject.js"></script>
<script type="text/javascript" src="js/swffit.js"></script>
<script type="text/javascript">
var flashvars = {};
var params = {};
params.menu="false";
params.allowscriptaccess="samedomain";
params.bgcolor="#351100";
params.scale= "noScale";
params.wmode="transparent";
var attributes = {};
attributes.id= "myFlash";
attributes.name= "myFlash";
attributes.align= "center";
swfobject.embedSWF('swf/myFlash.swf', 'myFlash', '100%', '100%', '9', 'swf/expressInstall.swf', flashvars, params, attributes);
swffit.fit('myFlash',1000,650,2000,1300, true, true);
</script>
<style type="text/css">
<!--
html, body { margin: 0;padding:0;background: #351100;overflow:hidden;height:100%; }
-->
</style>
</head>
<body>
<div align="center" id="myFlash">
<p>請安裝最新版的Flash Player</p>
<p>
<a href="http://www.adobe.com/go/getflashplayer">
<img src="http://www.adobe.com/images/shared/download_buttons/get_flash_player.gif" alt="Get Adobe Flash player" />
</a>
</p>
</div>
</body>
</html>

```

不過在我測試的時候，發現SWFFit 2.3.3在Mac(Leopard 10.5.8)的FireFox(version 3.6)下可能會出現一個奇特的情形(bug?!)：在全螢幕Flash的畫面中做任何的互動動作(例如隨便在畫面中點一下)，垂直和水平的視窗捲軸竟然同時出現了(而且還是撐到最大的那種@@)！但在PC上面卻沒有這個問題！可惜目前我還找不到解決的方法(知道的人麻煩提供一下吧！大感謝！)…但SWFFit 2.4 beta似乎沒這個問題！

有其它替代可行的方案嗎？目前我看到的有Flash Scaler以及SWF-Force-Size，有機會再來介紹。

引用至

[SWF FIT使用方法](http://benlibra.blogspot.tw/2010/02/swfobjectswffitflash.html)