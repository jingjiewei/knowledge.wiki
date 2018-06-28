# setup
## 1. Master Layout config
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

## 2. sw.js setup
```javascript		
var CACHE_NAME = 'whitesite-cache-v1';
var CACHED_URLS = [
		'/content/css/style.css'
    ];

self.addEventListener('install', function (event) {
	event.waitUntil(
		caches.open(CACHE_NAME).then(function (cache) {
			return cache.addAll(CACHED_URLS);
		})
	);
});

.....

self.addEventListener('activate', function (event) {
	event.waitUntil(
		caches.keys().then(function (cacheNames) {
			return Promise.all(
				cacheNames.map(function (cacheName) {
					console.log(cacheName);
					if (CACHE_NAME !== cacheName && cacheName.startsWith('whitesite-cache')) {
						return caches.delete(cacheName);
					}
				})
			);
		})
	);
});
```

# Fetching Patterns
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
For resources that do not change often and that we do not want to cache during the service worker’s install event, we can extend the cache, falling back to network pattern to save requests that have been returned from the network to the cache.

This effectively creates a system for caching resources on-demand. When a resource is first requested, it won’t be found in the cache. The service worker will retrieve it from the network, store it in the cache, and then return it. The next time this resource is requested again, it will be returned instantaneously from the cache:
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
For resources that do change from time to time, but where showing the latest version is less important than returning a fast response (e.g., user avatars), we can modify the cache, falling back to network pattern to always fetch the requested resource from the network even when it is found in the cache. This pattern delivers a fast response from the cache, while fetching a more up-to-date version and caching it in the background. Any changes to the resource fetched from the network will be available the next time the user requests this resource. This combines the benefits of a fast response with a relatively up-to-date response (the content shown is as fresh as it was the last time you requested it):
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

## 8. Network, falling back to cache with frequent updates
When it is important to always serve the latest version of a resource available, we can use this twist on the network, falling back to cache pattern. Like the original pattern, this one always attempts to fetch the latest version from the network, falling back to the cached version only if the network request fails. In addition, every time the network is accessed successfully, it updates the cache with the network response:
```javascript
self.addEventListener("fetch", function(event) {
  event.respondWith(
    caches.open("cache-name").then(function(cache) {
      return fetch(event.request).then(function(networkResponse) {
        cache.put(event.request, networkResponse.clone());
        return networkResponse;
      }).catch(function() {
        return caches.match(event.request);
      });
    })
  );
});
```