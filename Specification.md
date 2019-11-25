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