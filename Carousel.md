```
    function carousel(wraper, prev, next, speed) {
        var wraper = $(wraper);
        var prev = $(prev);
        var next = $(next);
        var w = wraper.find('li').outerWidth(true);
        var s = speed;

        next.on("click", function() {
            wraper.animate({
                'margin-left': -w
            }, function() {
                wraper.find('li').eq(0).appendTo(wraper);
                wraper.css({
                    'margin-left': 0
                });
            });
        });
        prev.on("click", function() {
            wraper.find('li:last').prependTo(wraper);
            wraper.css({
                'margin-left': -w
            });
            wraper.animate({
                'margin-left': 0
            });
        });
    }
```