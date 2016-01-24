설치를 하고, 데이터가 올라와 있다고 바로 사용할 수 있는것이 아닙니다.  
App이 돌아갈 수 있도록 Goose에 있는 설정과 맞춰줘야할 필요가 있습니다. 가장 중요하고 해야할 일이 많고 알아야할 것들이 많은 섹션입니다.

여기서 설명하는 설정은 Goose에서 preference와 navigation json값을 만들고 index.user.php 파일을 만들도록 하겠습니다.


### insert preference

앱에대한 대부분의 설정은 이 섹션에 있는 preference 데이터에서 저장됩니다.  
Goose의 JSON모듈에 가서 `JSON만들기`버튼을 누릅니다. 다음과 같은 json소스를 복사해서 `get source`버튼을 누르면 소스를 입력할 수 있는 창이 뜨는데 복사한 json소스를 붙여넣기 합니다.
```
{
     "meta": {
          "title": "First Gallery",
          "author": "redgoose",
          "keywords": "gallery",
          "description": "first gallery",
          "headerKey": "goose"
     },
     "header": {
          "h1": {
               "name": "First Gallery",
               "url": "/",
               "image": "./images/img-logo.png"
          }
     },
     "article": {
          "type": "markdown",
          "updateHit": true,
          "updateLike": true,
          "cookiePrefix": "goose-"
     },
     "srl": {
          "json_gnb": 6,
          "app": 2
     },
     "string": {
          "copyright": "Copyright 2016 Redgoose. All right reserved.",
          "intro_title": "Newstest"
     },
     "index": {
          "count": {
               "newstest": 10,
               "nest": 10,
               "pageScale": 4
          },
          "print_paginate": false,
          "print_moreitem": true
     }
}
```
값에대한 셜명은 다음 항목에서 참고하세요.

##### meta

app의 `<head/>`엘리먼트에서 사용되는 값들을 설정하는 값들입니다. 주로 어떤 사이트인지 설명을 기록하는 메타데이터들이므로 검색사이트(구글, 네이버, 다음)에 노출되려면 메타데이터들을 꼼꼼하게 입력해야 합니다.



| 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|
| title | string | First Gallery | 사이트 제목 |
| author | string | redgoose | 사이트 저작자 이름 |
| keyword | string | gallery | 사이트 키워드 |
| headerKey | string | goose |  |




### make index.user.php

먼저 app과 goose의 경로를 설정하도록 App의 루트경로에 `index.user.php` 파일을 만들어서 다음과 같은 내용을 만들어줍니다.

```
<?php
define('__GOOSE__', true);
define('__USE_GOOSE_SESSION__', true);
define('__GOOSE_ROOT__', '/goose'); // goose 경로
define('__GOOSE_LIB__', '../goose/core/lib.php'); // goose 라이브러리 파일 경로 (상대경로)
define('__PWD__', dirname(__FILE__)); // App 경로 (절대경로)
define('__ROOT__', '/app'); // App 경로
define('__ROOT_URL__', 'http://domain-name.com/app'); // App 경로 (http://... 포함된 전체경로)
define('__COOKIE_ROOT__', '/app'); // 쿠키가 저장되는 경로

define('DEBUG', true);

// set preference srl in json
$srl_json_pref = 5;
```

index.user.php 소스에서 `$srl_json_pref`값은 goose 관리자에서 json모듈의 srl값을 지정해주시면 됩니다.