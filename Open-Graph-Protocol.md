# Overview
Reference: [http://ogp.me/](http://ogp.me/)

Portal pages /video/{id} и /embed/{id} should contains OG tags.

It allows to provide required data for social networks while video sharing.

# Facebook
For Facebook we should use following tags:
```
<html prefix="og: http://ogp.me/ns#">
<head>
<title>The Rock (1996)</title>
<meta property="og:title" content="The Rock" />
<meta property="og:description" content="Created with ClickBerry Interactivity Creator" />
<meta property="og:image" content="http://ia.media-imdb.com/images/rock.jpg" />
<meta property="og:type" content="video" />
<meta property="og:video" content="%PLAYER%/?avsx=%AVSX%&video=%VIDEO%&autoPlay=true" />
<meta property="og:video:type" content="application/x-shockwave-flash" />
<meta property="og:video:width" content="853" />
<meta property="og:video:height" content="505" />
<meta property="og:url" content="http://www.imdb.com/title/tt0117500/" />
...
</head>
...
</html>
```

By leveraging Like & Share we can:
* Mark and share video moments
* Mark and share video objects