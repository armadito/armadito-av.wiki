Some ideas to optimize linux real-time protection

## cache

Basic: do not rescan file if it has not been modified since last scan!

Cache:

* mapping file path to {scan status, access timestamp}
* mapping also file content?
* on first access (and therefore scan), create a cache entry
* on following access, check if in cache and in this case use cached scan status
* limit cache size
* LRU algorithm to eject an entry from the cache
* on FAN_CLOSE_WRITE event eject the entry from the cache

Issue: potential vulnerability window between the FAN_CLOSE_WRITE event and the time at which the entry is removed from the cache. During this window, the entry is still in the cache (and considered clean) but file content has been modified. Fix: remove from cache on _OPEN_WRITE, but fanotify does not provide this event. OTOH inotify does provide this.

## kernel module

Make a kernel module that integrates the cache stuff, so that switches between kernel land and user land are less frequent, i.e. you don't need to go in user land for *every* file open.
