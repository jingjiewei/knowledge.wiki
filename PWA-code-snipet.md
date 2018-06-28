in master html
```javascript		
<script>
			(function() {
				'use strict';
				if (!('serviceWorker' in navigator)) {
					console.log('Service worker not supported');
						return;
				}
				navigator.serviceWorker.register('sw.js')
					.then(function() {
						console.log('Registered');
					})
					.catch(function(error) {
						console.log('Registration failed:', error);
					});
			})();
		</script>
```