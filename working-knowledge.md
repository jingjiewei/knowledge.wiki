    1.*************resize row equalise(jquery.evensteven)***********  
     $(window).on('resize', $.throttle(250, sidebarPodEqualise));
    function sidebarPodEqualise() {
          var sidebarWidth = $sidebarPods.parent().width();
	  if (sidebarWidth > 310) {
		$sidebarPods.evenSteven({
			columns: 2,
			resize: true
			});
	  } else {
		$sidebarPods.evenSteven({
			columns: 1,
			resize: true
		});
	  }
    }

# youtube

placeholder image url: 

`<img src="http://img.youtube.com/vi/@(Model.YouTubeId)/maxresdefault.jpg"/>`