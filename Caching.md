Often, when dealing with large amounts of data, we run into performance bottlenecks. These can happen for any number of reasons, and can mostly be avoided by good caching.
The use of cache is not limited to storing database and configuration data. Those are simply the two  examples to illustrate the effectiveness of cache. Cache is useful wherever you are getting the same data repeatedly, from anything slower than the actual cache system.

Our cache provider of choice is Memcached. It stores data in memory, in hash lookup tables so the data is quickly accessible without reading it from disk. Memcached is an open source HTTP caching system that can store huge amounts of key/value data for just such situations.
Other Caching Drivers can be extended with factory cache class

Caching is an important part of any large-scale application. It’s also not particularly hard to create a caching solution; the hard part is using it correctly. Whenever you need to make repeated requests for data or to any third-party service, consider using caching. Whenever you need to make repeated requests to the database or file system, consider using caching. You will almost always benefit from the use of caching, provided you only cache that which would take longer to retrieve if you weren’t using cache in the first place.
