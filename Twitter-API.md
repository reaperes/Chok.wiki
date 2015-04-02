- https://github.com/tweepy/tweepy

- http://tweepy.readthedocs.org/en/v3.2.0/api.html

- https://dev.twitter.com/rest/public/search
Geolocalization: The search operator “near” isn’t available in API, but there is a more precise way to restrict your query by a given location using the geocodeparameter specified with the template “latitude,longitude,radius”, for example, “37.781157,-122.398720,1mi”. When conducting geo searches, the search API will first attempt to find tweets which have lat/long within the queried geocode, and in case of not having success, it will attempt to find tweets created by users whose profile location can be reverse geocoded into a lat/long within the queried geocode, meaning that is possible to receive tweets which do not include lat/long information.

- https://dev.twitter.com/rest/public/rate-limiting
Search will be rate limited at 180 queries per 15 minute window for the time being, but we may adjust that over time. A friendly reminder that search queries will need to be authenticated in version 1.1.

- https://dev.twitter.com/oauth

- what is oauth
https://ethdemor.wordpress.com/2012/01/28/%ED%8A%B8%EC%9C%84%ED%84%B0-api-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-oauth-access-token-%EC%96%BB%EA%B8%B0/
application-only
https://dev.twitter.com/oauth/application-only