# Overview
ClickBerry Extension JW Player Plugin extends standard JW Player with functionality of tagging objects and moments inside video, sharing of video tags to social networks and playing of video tags. These features are implemented by means of ClickBerry Extension SDK. 

ClickBerry Extension JW Player Plugin can be integrated with any third party website on the condition that this website meets technical requirements described in the current documentation.

Integration with third party websites implies that tagging (or creation of video tags) and tags playback takes place on the same website. 

# Glossary
**Player landing page** - page of third party website where playback of video tags takes place.

# Technical requirements

## Requirements to video files
ClickBerry JW Player Extension plays videos with flash verison of JW Player with disabled Stage Video acceleration feature. Currently input video files formats are restricted to the following:
* [MP4](http://en.wikipedia.org/wiki/MP4) videos using the [H.264](http://en.wikipedia.org/wiki/H.264) video codec and the [AAC](http://en.wikipedia.org/wiki/Advanced_Audio_Coding) audio codec.
* [FLV](http://en.wikipedia.org/wiki/FLV) videos using the [H.263](http://en.wikipedia.org/wiki/H.263) video codec and the [MP3](http://en.wikipedia.org/wiki/MP3) audio codec.

## Flash cross-domain security requirements
Input video file may have an arbitrary URL on the condition that server that stores this video file allows access to this files from Flash applications located on an arbitrary domain.

To achieve this one need to add to the root directory of the webserver (that stores video files) crossdomain.xml file with either of the following contents:
```
<cross-domain-policy xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.adobe.com/xml/schemas/PolicyFile.xsd">
  <site-control permitted-cross-domain-policies="all"/>
  <allow-access-from domain="*"/>
</cross-domain-policy>
```

**Note**: Without granting permission to access video files to applications from any domain tag's screenshot generation will fail.

# Installation of ClickBerry Extension JW Player Plugin
To install ClickBerry Extension JW Player Plugin one need to add the following parameters to the JW Player 6 config:
```
<script type="text/javascript">
    jwplayer("player").setup({
        flashplayer: "%LINK TO JW PLAYER SWF FILE%",
        width: 640,
        height: 395,
        primary: "flash",
        playlist: [
          {
            provider: "https://az411958.vo.msecnd.net/extensions/jwplayer/%JW EXTENSION VERSION%/mediaprovider.swf",
            sources: [{
                        file: "%VIDEO LINK%",
                        type: "flv"
                      }
                      ]
          }
        ],
        plugins: {
            "https://az411958.vo.msecnd.net/extensions/jwplayer/%JW EXTENSION VERSION%/JWPlayerPlugin6.swf": {
                googleAnalyticsId: "%GOOGLE ANALYTICS ID%",
                subscriptionId: "%SUBSCRIPTION ID%",
                linkTracker: "%LINK TRACKER SUBDOMAIN%"
            },
            ...other plugins
        }
        }
});
</script>
```

For JW Player 5:
```
<script type='text/javascript'>
jwplayer('player').setup({
    'width': 640,
    'height': 395,
    'modes': [{
        'type': "flash",
        'src': "%LINK TO JW PLAYER SWF FILE%"
    }],
    "file": "%VIDEO LINK%",
    'plugins': {
        "https://az411958.vo.msecnd.net/extensions/jwplayer/%JW EXTENSION VERSION%/JWPlayerPlugin5.swf": {
                googleAnalyticsId: "%GOOGLE ANALYTICS ID%",
                subscriptionId: "%SUBSCRIPTION ID%",
                linkTracker: "%LINK TRACKER SUBDOMAIN%"
        }
    }
});
</script>
```

# Configuration parameters
Full list of supported plugin config parameters:

| Param Name | Description | Valid values | Mandatory / Optional | Default |
|:---|:---|:---|:---|:---|
| autoPlay | defines whether video playback will be started automatically | 1, 0 | optional | 1 |
| clickberryPortal | id of the ClickBerry Portal used to upload and play tags | qa, clickberry, pl, auto | optional | clickberry |
| playerLandingPage | URL of the page where video tag will be played | absolute URL | optional | window.location.toString() |
| customProductName | Overrides default product name used in Facebook posts | non-empty string | optional | "ClickBerry JW Player Extension" |
| cbidEnabled | shows whether cbid parameter will be appended to playerLandingPage URL | false, true | optional | true |
| googleAnalyticsId | Identifier of client's Google Analytics counter | valid GA counter id | optional | - |
| subscriptionId | Client subscription identifier | non-empty String | mandatory |   |
| linkTracker | Subdomain of clbr.tv domain that will be used as Link Tracker host. | qa, pl, auto | optional | defaults to "clbr.tv" |
