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

# triangle arrow dropdown

`.c-navigation__seasons:before {`
    `content: '';`
    `display: block;`
    `position: absolute;`
    `left: calc(50% - 9px);`
    `bottom: -18px;`
    `width: 0;`
    `height: 0;`
    `border: 9px solid transparent;`
    `border-top-color: #dcdcdc;`
`}`