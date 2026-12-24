// Cache v4 : force le chargement de la nouvelle version d'Énergie Henry
const C = 'energie-v4';
self.addEventListener('install', e => {
  e.waitUntil(caches.open(C).then(c => c.addAll(['./', 'index.html'])));
  self.skipWaiting();
});
self.addEventListener('activate', e => {
  e.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(k => k.startsWith('energie-') && k !== C).map(k => caches.delete(k)))));
  self.clients.claim();
});
self.addEventListener('fetch', e => e.respondWith(
  fetch(e.request).then(r => {
    if (r.ok && e.request.method === 'GET') {
      const copy = r.clone();
      caches.open(C).then(c => c.put(e.request, copy));
    }
    return r;
  }).catch(() => caches.match(e.request))
));
