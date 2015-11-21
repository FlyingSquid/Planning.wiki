#Important Papers and Documents

| Paper | Writeup(s)| Author |
|-------|---------|--------|
|[Google Flywheel](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43447.pdf)|[Quick summary](#Flywheel) | [Siddhartha Prasad](http://sidprasad.github.io/)|
|[ATS Manual](https://trafficserver.readthedocs.org/en/latest/) | [Thoughts on ATS Cache Architecture](#ATSCache) | [Jim Mao](http://jmao01.github.io/) |
| [Emulab Tutorial](https://wiki.emulab.net/wiki/Tutorial)| [Quick Intro](#emulab)| [Jim Mao](http://jmao01.github.io/) |
| [ATS Caching API](https://docs.trafficserver.apache.org/en/4.2.x/sdk/io-guide/guide-to-cache-api.en.html)| ?? | ??|

## Documentation

[1] [Rolling the D2O: Choosing an Open Source HTTP Proxy Server] (https://www.usenix.org/conference/lisa12/rolling-d2o-choosing-open-source-http-proxy-server) `L. Hedstrom. Rolling the D2O: Choosing an Open Source HTTP Proxy Server. In Proceedings of the 26th USENIX Large Installation System Administration Conference (LISA). USENIX Association San Diego, CA, USA, 2012.`

[2] [Apache Traffic Server: More Than Just a Proxy] (https://www.usenix.org/conference/lisa11/apache-traffic-server-more-just-proxy) `L. Hedstrom. Apache Traffic Server: More Than Just a Proxy. In Proceedings of the 25th USENIX Large Installation System Administration Conference (LISA). USENIX Association Boston, MA, USA, 2011.`

[3] [Getting started with ATS](https://trafficserver.readthedocs.org/en/stable/getting-started.en.html)

[4] [More on ATS caches](https://trafficserver.readthedocs.org/en/stable/arch/cache/cache-data-structures.en.html)

--------------------------------------------------------------------------


## Flywheel: Google's Data Compression Proxy for the Mobile Web <a name="Flywheel"> </a>

###Quick thoughts

- Flywheel is an HTTP proxy service that compresses responses in-flight between
servers and client browsers.
- This paper describes Flywheel, a proxy service
integrated into Chrome for Android and iOS that compresses
proxied web content.
- It seems like a lot of the gain is due to the tests being run by **Google**.
When you have server and browser infrastructure that can cooperate, and you have resources
enough to actually change the web, Flywheel can compress at ~50%.
- Uses `SDPY` and `WebIP` compression formats.


### Their Motivation

1. Mobile Internet usage is large and is growing rapidly
2. Emerging markets are a big deal, but growth is hampered by cost of data, etc.
3. The internet adopts new technologies slowly


### Implementation and Design details

- Given the sensitivity of data, Flywheel is an opt-in service.
- For similar reason `HTTP` only. No `HTTPS`. Complies with standards, maintains transparency.
- Uses `SDPY` compression.
- **Interesting**: Proxy bypass allows for 'normal' access when content is inaccessible to the proxy (for example, behind a firewall)
- Can *fall-back* to unencrypted `HTTP`.
- Server side: Multiplexed fetching where the fetch service is distinct from the proxy
- Server side: Data reduction, decision to compress the response based on content type.
- **NEED TO LOOK AT**: Pre-connect and pre-fetch

### Caching

	"Flywheel acts as a customized HTTP cache"

- This is not easily summarized. See section `3.3.4` of the paper.


### Papers that relate to some big ideas here

- Proxies as caching mechanisms for HTTP: `C.-H. Chi, J. Deng, and Y.-H. Lim. Compression
Proxy Server: Design and Implementation. USITS
’99.`

- Prefetching: ` C. Bouras, A. Konidaris, and D. Kostoulas. Predictive
Prefetching on the Web and its Potential Impact
in the Wide Area. WWW ’04.`

- SPDY and Mobile: `J. Erman, V. Gopalakrishnan, R. Jana, and K. Ramakrishnan.
Towards a SPDY’ier Mobile Web?
CoNEXT ’13.`

-----------------------------------------------------------------------------------

## Thoughts on the ATS Cache Architecture<a name="ATSCache"> </a>

**Would be great to get Sunjay's insights here**

- All objects identified by a globally unique cache key. 
- Persistent storage is an undifferentiated collection of bytes that does not use the file system of the host operating system.
- Storage is made up of cache spans. Each cache span is divided into cache stripes and each cache volume is a collection of those stripes.
- Cache stripe content is tracked within a directory. Each directory has a fixed size of cache stripe size / average object size. Thus, increasing the average object size will decrease the number of objects that can fit into the cache.
- Each stripe directory contains buckets of 4 entries, with the first entry zeroed and the last three entries put on the corresponding segment free list in the stripe header. These buckets are grouped into equal sized segments.
- Cache IDs are computed from a cache key, which is the URI of the content. These cache IDs are then hashed to a bucket.
- Cache stripe content is used as a circular buffer where new objects overwrite the least recently cached objects. 

------------------------------------------------------------------------------------

## Quick Intro to Emulab <a name="emulab"> </a>

Emulab is a network testbed that can emulate many different network topologies based on a given `.ns` (Network Simulator) file. Each node defined in the `.ns` file will be assigned a real physical machine in the Emulab testbed. The user can specify bandwidth, latency, loss, LAN speed, etc.

Once an Emulab machine is created, the user can SSH into the .emulab.net machine and run our ubuntuEC2_setup.sh script to set up ATS on the .emulab.net machine. The user can then cURL from this `.emulab.net` machine to another `.emulab.net` machine and use cURL's built-in timing functionalities to time the roundtrip.

------------------------------------------------------------------------------------

## AWS Resources

- https://aws.amazon.com/blogs/aws/introducing-the-aws-sdk-for-c/
- https://github.com/awslabs/aws-sdk-cpp
