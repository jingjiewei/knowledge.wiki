# in master html
```javascript		
<script>
(function () {
	'use strict';
	if (!('serviceWorker' in navigator)) {
		console.log('Service worker not supported');
		return;
	}
	navigator.serviceWorker.register('sw.js')
		.then(function () {
			console.log('Registered');
		})
		.catch(function (error) {
			console.log('Registration failed:', error);
		});
})();
</script>
```
# Patterns
## 1. Cache only
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    caches.match(event.request)
  );
});
```
## 2. Cache, falling back to network
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    caches.match(event.request).then(function(response) {
      return response || fetch(event.request);
    })
  );
});
```
## 3. Network only
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    fetch(event.request)
  );
});
```

## 4. Network, falling back to cache
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    fetch(event.request).catch(function() {
      return caches.match(event.request);
    })
  );
});
```

## 5. Network, falling back to cache
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    fetch(event.request).catch(function() {
      return caches.match(event.request);
    })
  );
});
```

## 6. Cache on demand
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    caches.open("cache-name").then(function(cache) {
      return cache.match(event.request).then(function(cachedResponse) {
        return cachedResponse || fetch(event.request).then(
          function(networkResponse) {
          cache.put(event.request, networkResponse.clone());
          return networkResponse;
        });
      })
    })
  );
});
```

## 7. Cache, falling back to network with frequent updates
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    caches.open("cache-name").then(function(cache) {
      return cache.match(event.request).then(function(cachedResponse) {
        var fetchPromise =
          fetch(event.request).then(function(networkResponse) {
            cache.put(event.request, networkResponse.clone());
            return networkResponse;
          });
        return cachedResponse || fetchPromise;
      })
    })
  );
});
```