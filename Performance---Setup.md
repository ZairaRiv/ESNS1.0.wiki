The main concern of the website is performance.  Potentially up to 20,000 students could be using the website at once.

There are two main areas of concern.  CPU usage on the MySQL database and bandwidth.  I address how these concerns are managed while describing, briefly, the infrastructure of the website.

# Client Browsers
## Rendering the UI and Maps

The website was constructed as a single page app, and all visual changes being the result of JSON requests to the load balancer below. The biggest bandwidth and CPU concern initially was the shooter location map, which needs to be created dynamically when updates occur.  In testing, we could not get JPEGs or GIFs to fall below 200K when representing the CSUF campus.  

We solved the problem by offloading the creation of the map to the client.  The client constructs an SVG map from scratch via JavaScript, relieving the web servers of the processing burden and drastically lowering network bandwidth needs.  Due to only needing to pass polygonal coordinates to the SVG constructor via JSON, drawing the campus now only takes 2.2KB of data, and updates regarding the shooter's location takes less than 500B (yes, bytes) per pull.  If bandwidth continued to be a concern, it is possible to change the rate of client pull rate dynamically via the shooter updates.  

Thanks to our low-bandwidth design and further help from NGINX module "gzip", the shooter report/map page only requires 4.9KB for _all_ assets.

# NGINX Proxy
## Load Balancer + Caching Server

NGINX is the layer clients (browsers) interact with on the website.  NGINX caches JSON files from the next layer of web server(s) and serves them until the cache expires.  The cache expiration timeouts are configurable inside the NGINX config file and can be modified at will while the server is running.  Unexpected high loads, where greater caching is needed, could be made while the website is live.  At _minimum_, this protects the web servers and MySQL server from processing more than 1 "select" per second, no matter how many clients are pulling.

The load balancer also provides redundancy in case of web server failure, as failed web servers are automatically removed from the pool.  NGINX Proxy itself can be redundant with the use of KeepAliveD.

# NGINX Web Server(s)
## Compiling MySQL Results into JSON

Behind the load balancer can sit any number of web servers, as many as required, that serve as our API layer.  This is done via simple PHP files.  The PHP files can also handle security access to the JSON, as well as potential MySQL injection attacks.  Due to the caching benefits of being behind the load balancer, CPU usage is likely to be low, even in extreme circumstances.

# MySQL
## Keeping Track of Locations

With the load balancer and web servers handling the bulk of the load regarding "select"-type statements, the MySQL server is left to mainly process updates from students and administrators.  This is still an area of concern, even with all the above steps taken.  Solutions include using a MySQL Cluster, coordinating MySQL updates into batches and/or actively throttling client pulls via increased cache times at the load balancer level.

# On-Site Hosting

Thanks to the segmented design, it would be entirely possible to host parts of the website on campus.  For example, going to https://www.esns.life could be configured to serve JSON locally to IP addresses hosted on campus.  The load balancers and web servers could be hosted on site, with only the MySQL database being offsite.  There are many configuration options possible to help solve network resource problems.

Current performance metrics:  1 CPU+512M RAM can handle 20,000 updates to MySQL in 112 seconds.
