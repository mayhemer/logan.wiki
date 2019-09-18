## `nsHttpChannel`

properties:
* `url`, full url of the request, as passed to Init method, immutable
* `proxy-resolve-time`, the time proxy resolution took
* `has-proxy`, set true if given non-null proxyInfo object (but it also means `["direct"]` proxy info!)
* `sts-found`, present and true if the host is a HSTS host; doesn't mean we will upgrade
* `revalidates-cache`, present only when a cache entry was found, true if we go to the server to validate, false if we don't
* `cos-before-trans-open`, value of `ClassOfService` flags (dec) at the time we are creating the transaction
* `priority-before-trans-open`, priority value at the time we are creating the transaction
* `from-cache`, present and true when we are loading a cached content (not the server response, if there were any)
* `start-time`, relative time since opening of the channel to the last `nsHttpChannel::OnStartRequest` call

states:
