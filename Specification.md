## Ajax response
### IP 등록용
#### host : GET https://apis.pooq.co.kr/ip?apikey=E5F3E0D30947AA5440556471321BB6D9&credential=none&device=pc&drm=wm&partner=pooq&pooqzone=none&region=kor&targetage=auto
#### request
```
:authority: apis.pooq.co.kr
:method: GET
:path: /ip?apikey=E5F3E0D30947AA5440556471321BB6D9&credential=none&device=pc&drm=wm&partner=pooq&pooqzone=none&region=kor&targetage=auto
:scheme: https
accept: application/json
accept-encoding: gzip, deflate, br
accept-language: ko,en-US;q=0.9,en;q=0.8,ja;q=0.7,th;q=0.6
origin: https://www.wavve.com
referer: https://www.wavve.com/live/index.html
sec-fetch-mode: cors
sec-fetch-site: cross-site
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.108 Safari/537.36
```
#### query
```
apikey: E5F3E0D30947AA5440556471321BB6D9
credential: none
device: pc
drm: wm
partner: pooq
pooqzone: none
region: kor
targetage: auto
```
#### response header
```
access-control-allow-credentials: true
access-control-allow-headers: Origin, Content-Type, Authorization, Accept, X-Request-With
access-control-allow-methods: GET, POST, PUT, DELETE, OPTIONS
access-control-allow-origin: *
content-length: 47
content-type: application/json; charset=UTF-8
date: Mon, 25 Nov 2019 12:40:15 GMT
status: 200
via: kong/0.11.2, 1.1 9b42bb5bc537e01223cfa720cd3f8d14.cloudfront.net (CloudFront)
x-amz-cf-id: fzrheal0aeHx3fD2VoqHXW5x3xkka9gGqPEp3tfV6GbB7m0l1KfkbQ==
x-amz-cf-pop: ICN55-C1
x-cache: Miss from cloudfront
x-kong-proxy-latency: 0
x-kong-upstream-latency: 0
```

#### response
```json
{"ip":"211.185.5.125","iskr":"y","isjaws":"n"}

```

### Live info list
#### host : GET https://apis.pooq.co.kr/cf/band/pooqlive2/pooqLive2?contenttype=channel&WeekDay=all&uitype=LN2&uiparent=GN3-LN2&uirank=8&broadcastid=11786&offset=0&limit=20&apikey=E5F3E0D30947AA5440556471321BB6D9&credential=none&device=pc&drm=wm&partner=pooq&pooqzone=none&region=kor&targetage=auto
Request Method: GET

#### Request header
```
:authority: apis.pooq.co.kr
:method: GET
:path: /cf/band/pooqlive2/pooqLive2?contenttype=channel&WeekDay=all&uitype=LN2&uiparent=GN3-LN2&uirank=8&broadcastid=11786&offset=0&limit=20&apikey=E5F3E0D30947AA5440556471321BB6D9&credential=none&device=pc&drm=wm&partner=pooq&pooqzone=none&region=kor&targetage=auto
:scheme: https
accept: application/json
accept-encoding: gzip, deflate, br
accept-language: ko,en-US;q=0.9,en;q=0.8,ja;q=0.7,th;q=0.6
origin: https://www.wavve.com
referer: https://www.wavve.com/live/index.html
sec-fetch-mode: cors
sec-fetch-site: cross-site
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.108 Safari/537.36
```

#### request query
```
contenttype: channel
WeekDay: all
uitype: LN2
uiparent: GN3-LN2
uirank: 8
broadcastid: 11786
offset: 0
limit: 20
apikey: E5F3E0D30947AA5440556471321BB6D9
credential: none
device: pc
drm: wm
partner: pooq
pooqzone: none
region: kor
targetage: auto
```
#### response header
```
access-control-allow-credentials: true
access-control-allow-headers: X-Requested-With,content-type
access-control-allow-methods: GET, POST, OPTIONS, PUT, PATCH, DELETE
access-control-allow-origin: *
cache-control: max-age=60
content-length: 21146
content-type: application/json; charset=utf-8
date: Mon, 25 Nov 2019 12:40:15 GMT
status: 200
via: kong/0.11.2, 1.1 9b42bb5bc537e01223cfa720cd3f8d14.cloudfront.net (CloudFront)
x-amz-cf-id: 15snxxi9o3FSxS6WlWypuJP7_3Vm4tjJShUD8fmjnh9PLqC1nO9BRg==
x-amz-cf-pop: ICN55-C1
x-cache: Miss from cloudfront
x-kong-proxy-latency: 0
x-kong-upstream-latency: 5
x-pooq-api-explain: [cached]total 1.46, cache.get(api/band) 1.35
```
#### response
```
{
  "type": "pooq_band",
  "gen_time": "cf-band-pooqlive2-get-1574685614114",
  "version": "1.0",
  "band": {
    "cell_type": "band_2",
    "celllist": [
      {
        "thumbnail": "img.pooq.co.kr/service30/pooqlive/K27.jpg",
        "force_refresh": "n",
        "top_taglist": [],
        "age": "",
        "age_tag": "",
        "bottom_taglist": [],
        "time": "",
        "progress": "0.73",
        "rank": "",
        "title_list": [
          {
            "icon": "",
            "maxline": "1",
            "text": "KBS  뮤직뱅크 클래식"
          },
          {
            "icon": "",
            "text": "2000년 5월23"
          }
        ],
        "event_list": [
          {
            "type": "on-click",
            "url": "uievent3.pooq.co.kr/uievent",
            "method": "post",
            "bodylist": [
              "type:click",
              "uirank:8",
              "uiparent:GN3-LN2",
              "uicode:K27",
              "timestamp:$TIMESTAMP"
            ],
            "add_common_params": "y",
            "add_credential": "y"
          },
          {
            "type": "on-navigation",
            "url": "/player/live.html?channelid=K27",
            "method": "get",
            "bodylist": [],
            "add_common_params": "y",
            "add_credential": "y"
          }
        ]
      }
    ]
  }
}
```

### AWS key 발급
#### host
GET https://apis.pooq.co.kr/streaming?device=pc&partner=pooq&pooqzone=none&region=kor&drm=wm&targetage=auto&apikey=E5F3E0D30947AA5440556471321BB6D9&credential=none&contentid=K27&contenttype=live&action=hls&quality=1080p&deviceModelId=Windows%2010&guid=9da63e7e-092a-11ea-ba65-16c12a8dde0e&lastplayid=&authtype=cookie&isabr=y&ishevc=n

#### request header
```
:authority: apis.pooq.co.kr
:method: GET
:path: /streaming?device=pc&partner=pooq&pooqzone=none&region=kor&drm=wm&targetage=auto&apikey=E5F3E0D30947AA5440556471321BB6D9&credential=none&contentid=K27&contenttype=live&action=hls&quality=1080p&deviceModelId=Windows%2010&guid=9da63e7e-092a-11ea-ba65-16c12a8dde0e&lastplayid=&authtype=cookie&isabr=y&ishevc=n
:scheme: https
accept: */*
accept-encoding: gzip, deflate, br
accept-language: ko,en-US;q=0.9,en;q=0.8,ja;q=0.7,th;q=0.6
content-type: application/x-www-form-urlencoded
origin: https://www.wavve.com
referer: https://www.wavve.com/player/live?channelid=K27
sec-fetch-mode: cors
sec-fetch-site: cross-site
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.108 Safari/537.36
```

#### request query
```
device: pc
partner: pooq
pooqzone: none
region: kor
drm: wm
targetage: auto
apikey: E5F3E0D30947AA5440556471321BB6D9
credential: none
contentid: K27
contenttype: live
action: hls
quality: 1080p
deviceModelId: Windows 10
guid: 9da63e7e-092a-11ea-ba65-16c12a8dde0e
lastplayid: 
authtype: cookie
isabr: y
ishevc: n
```

#### response header
```
access-control-allow-credentials: true
access-control-allow-headers: X-Requested-With,content-type
access-control-allow-methods: GET, POST, OPTIONS, PUT, PATCH, DELETE
access-control-allow-origin: *
content-encoding: gzip
content-type: application/json; charset=utf-8
date: Mon, 25 Nov 2019 12:47:25 GMT
status: 200
vary: Accept-Encoding
via: kong/0.11.2, 1.1 1503302651a9967757dc1dc6aab63d68.cloudfront.net (CloudFront)
x-amz-cf-id: X-zckEq4A4FdcZXwzTgg7u9med65Jka6rsFsRQh1_fPI8ANgKqwo7A==
x-amz-cf-pop: ICN51-C1
x-cache: Miss from cloudfront
x-kong-proxy-latency: 0
x-kong-upstream-latency: 9
```

#### response body
```
{
  "play": "p",
  "prerollad": {},
  "authtype": "cookie",
  "playurl": "https://live-k27.cdn.pooq.co.kr/hls/K27/1/live2000.m3u8?buffer=10",
  "liveurl": "",
  "etcurl": "https://live-common.cdn.pooq.co.kr/etc/K27/1/",
  "awscookie": "CloudFront-Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiKi9obHMvSzI3LzEvKiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTU3NDY4NjY0NX0sIklwQWRkcmVzcyI6eyJBV1M6U291cmNlSXAiOiIyMTEuMTg1LjUuMC8yNCJ9fX1dLCJ0aWQiOiI2MDQ1IiwidmVyIjoiMyJ9;CloudFront-Signature=UP7W5UUealRKHIjfbhOO5pQUVtMyaP0sHnNdEJG04FnChUem3h2LrVk4WkYoXcqN1kPhAAJ31uomQw8gC3cWkyjLNTpdvFTwTFfAVdkRsS2R2MOVPh6IkPi4NoIMF~iSpuk95FRJRRgDYYYhR4ESixqF5-aksCYBhMnYTCzbG813~iCG6LTH2vkfDDBoPHUPZCh70hSPobtxrciizSwHKZ2EmVqx3Th-NedTlgvR7QRlA6B9zGTuBix8FGNsl6IFOz4lyjGR3ggNOfEVE4CWSRY-30ombvK1W0nHedcIJ456EGhAOGNK1g5P0devY3GUCgr7KEVSLDYBjAXLPR8piQ__;CloudFront-Key-Pair-Id=APKAJ6KCI2B6BKBQMD4A",
  "issue": "2019-11-25 21:47:25KSTKST",
  "playid": "",
  "qualities": {
    "ishevc": "n",
    "pagecount": "4",
    "count": "4",
    "list": [
      {
        "id": "720p",
        "name": "HD",
        "marks": "",
        "filesize": "0 MB"
      },
      {
        "id": "480p",
        "name": "SD",
        "marks": "",
        "filesize": "0 MB"
      },
      {
        "id": "360p",
        "name": "모바일화질",
        "marks": "",
        "filesize": "0 MB"
      },
      {
        "id": "100p",
        "name": "오디오모드",
        "marks": "",
        "filesize": "0 MB"
      }
    ]
  },
  "quality": "720p",
  "preview": {
    "previewbtn": "login,join",
    "previewmsg": "[미리보기] 로그인하면 SD화질을 무료로 시청할 수 있어요.",
    "exittitle": "[미리보기 종료]",
    "exitbtn": "login,join",
    "exitmsg": "전체영상은 \n 이용권 구매 후 시청하세요. \n (SD화질은 무료시청)"
  },
  "chargedtype": "n",
  "pricetype": "n",
  "concurrencygroup": "1",
  "playtime": "0",
  "onairvod": {},
  "drmtype": "",
  "drm": {},
  "previewtime": "60",
  "nexttriggerseconds": "30",
  "marketing": {},
  "postscreen": "recommend",
  "country": "KR"
}
```

### master m3u8
master m3u8을 불러오는 ajax는 없어보인다. url이 단순한 걸 봐선 채널명에서 자동 추출하는 걸지도 모르겠다. 확인 필요
#### host
get https://live-k27.cdn.wavve.com/hls/K27/1/live2000.m3u8?buffer=10
#### request header
```
:authority: live-k27.cdn.wavve.com
:method: GET
:path: /hls/K27/1/live2000.m3u8?buffer=10
:scheme: https
accept: */*
accept-encoding: gzip, deflate, br
accept-language: ko,en-US;q=0.9,en;q=0.8,ja;q=0.7,th;q=0.6
cookie: _fbp=fb.1.1573988922701.1754361684; _ga=GA1.2.750576171.1573988923; close-popup=1; tooltip=%7B%22vod%22%3Atrue%2C%22live%22%3Atrue%7D; pz=%7B%22isPooqzone%22%3Afalse%7D; _gid=GA1.2.1076419249.1574685294; CloudFront-Key-Pair-Id=APKAJ6KCI2B6BKBQMD4A; _gat_gtag_UA_119955855_1=1; CloudFront-Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiKi9obHMvSzI3LzEvKiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTU3NDY4NjgyNn0sIklwQWRkcmVzcyI6eyJBV1M6U291cmNlSXAiOiIyMTEuMTg1LjUuMC8yNCJ9fX1dLCJ0aWQiOiI2MjI2IiwidmVyIjoiMyJ9; CloudFront-Signature=eDw-GWdnX7tWR9GRslGu3RrXmikqEo4pcrtds3qk-PLWpPx4N7th-MkRPOHRuL6Ek6c5Fav%7E62lnOlkXJFQluujsVoW8odT0mG9xurlietPDuDK6nR2r646CESgsEIROuJ%7EP5TvrjrCWXNyopZmC-gYQncnSsGzDy3Oshv8jGXsEbzIjbHqeZzilMWBXylfDsS4HYcVpF5N5umQCiVo72GUjHzKOl%7EipjlKmfjUlFdj-mYKW1aJTmF4LGs2LlCnl%7EuryhX9Za55F70I5dlOEWw0hiUG5Nmtff1d-MABpcLPge%7E0eULf6asa9o5EZUEIAV42kuZzUBxK42Iv1MCHV7A__
if-modified-since: Mon, 25 Nov 2019 12:46:30 GMT
origin: https://www.wavve.com
referer: https://www.wavve.com/player/live?channelid=K27
sec-fetch-mode: cors
sec-fetch-site: same-site
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.108 Safari/537.36
```
#### request query
```
buffer: 10
```
#### response header
```
accept-ranges: bytes
access-control-allow-credentials: true
access-control-allow-methods: GET, HEAD
access-control-allow-origin: https://www.wavve.com
access-control-max-age: 3000
cache-control: max-age=60,s-maxage=60
content-length: 597
content-type: application/vnd.apple.mpegurl
date: Mon, 25 Nov 2019 12:50:22 GMT
last-modified: Mon, 25 Nov 2019 12:50:22 GMT
server: nginx
status: 200
via: 1.1 a6ab345505905317042e086e1f18d373.cloudfront.net (CloudFront)
x-amz-cf-id: vywIEAf0QEp7xC8z563ZEdYMdSuJh1yL3kdoVOcdPOCoAHvlQjMalQ==
x-amz-cf-pop: ICN55-C1
x-cache: Hit from cloudfront
```

#### response body
```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:PROGRAM-ID=150,BANDWIDTH=150000,CODECS="avc1.77.22,mp4a.40.5",RESOLUTION=480x270
150/live.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=250,BANDWIDTH=250000,CODECS="avc1.77.22,mp4a.40.5",RESOLUTION=480x270
250/live.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=500,BANDWIDTH=500000,CODECS="avc1.77.30,mp4a.40.5",RESOLUTION=640x360
500/live.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=1000,BANDWIDTH=1000000,CODECS="avc1.77.31,mp4a.40.5",RESOLUTION=854x480
1000/live.m3u8
#EXT-X-STREAM-INF:PROGRAM-ID=2000,BANDWIDTH=2000000,CODECS="avc1.77.31,mp4a.40.5",RESOLUTION=1280x720
2000/live.m3u8
```