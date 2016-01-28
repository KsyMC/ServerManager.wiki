http://www.jsoneditoronline.org/ 이곳을 강력 추천합니다.

![](http://i.imgur.com/FNuInuc.png)

그냥 GUI.

    {
        "name": "ExamplePlugin",
        "version": "1.0",
        "sm-version": 18,
        "website": "http://www.example.com",
        "description": "플러그인 예제",
        "author": "KsyMC",
        "commands": {
            "example": {
                "description": "명령어 예제",
                "usage": "/example / ex",
                "aliases": [
                    "ex"
                ]
            }
        }
    }

뭐 그냥 보시면 PMMP나 버킷의 plugin.yaml과 똑같습니다.
http://wiki.bukkit.org/Plugin_YAML 에서 가져왔습니다.

![](http://i.imgur.com/h1W9VfP.png)

하나 다른게 있습니다.
sm-version 인데요, 현재 서버매니저의 버전 코드(versionCode)랑 동일해야 합니다.

제작에 크게 중요하진 않지만 혹시나 버킷플러그인 <--> 서버매니저플러그인 전환이 필요하다면 :
json을 yaml로 바꿔주는 사이트 http://jsontoyaml.com/
yaml을 json으로 바꿔주는 사이트 http://yamltojson.com/

다음 강좌는 [빌드/설치편]