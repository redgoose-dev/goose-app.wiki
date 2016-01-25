설치를 하고, 데이터가 올라와 있다고 바로 사용할 수 있는것이 아닙니다.  
App이 돌아갈 수 있도록 Goose에 있는 설정과 맞춰줘야할 필요가 있습니다. 가장 중요하고 해야할 일이 많고 알아야할 것들이 많은 섹션입니다.

여기서 설명하는 설정은 Goose에서 preference와 navigation json값을 만들고 index.user.php 파일을 만들도록 하겠습니다.



### insert preference

앱에대한 대부분의 설정은 이 섹션에 있는 preference 데이터에서 저장됩니다.  
Goose의 JSON모듈에 가서 `JSON만들기`버튼을 누릅니다. 다음과 같은 json소스를 복사해서 `get source`버튼을 누르면 소스를 입력할 수 있는 창이 뜨는데 복사한 json소스를 붙여넣기 합니다.

이 데이터의 srl값을 확인하여 [make index.user.php](https://github.com/goose-dev/app-first-gallery/wiki/Settings#make-indexuserphp) 섹션에서 수정해주셔야 합니다.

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

#### meta

app의 `<head/>`엘리먼트에서 사용되는 값들을 설정하는 값들입니다. 주로 어떤 사이트인지 설명을 기록하는 메타데이터들이므로 검색사이트(구글, 네이버, 다음)에 노출되려면 메타데이터들을 꼼꼼하게 입력해야 합니다.

| 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|
| title | string | First Gallery | 사이트 제목 |
| author | string | redgoose | 사이트 저작자 이름 |
| keyword | string | gallery | 사이트 키워드 |
| headerKey | string | goose | 비동기 통신을 위한 key |

#### header

페이지의 상단 영역에서 사용되는 값들을 설정합니다.

| 그룹 | 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|-----|
| h1 | name | string | First Gallery | 사이트 제목 |
| h1 | url | string | / | 로고를 클릭하면 이동하는 페이지 주소 |
| h1 | image | string | ./images/img-logo.png | 로고 이미지 경로 |

#### article

글 본문에 대한 설정값들입니다.

| 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|
| type | string | markdown | 본문 문서타입 (markdown,text,html) |
| updateHit | boolean | true | 조회수 업데이트 기능 |
| updateLike | boolean | true | 좋아요 기능 |
| cookiePrefix | string | goose- | 좋아요와 조회수 중복체크를 위한 쿠키값 prefix값 |

#### srl

app과 goose의 모듈 데이터 연결을 위한 고유번호(srl)값 설정입니다.

| 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|
| json_gnb | int | 3 | 네비게이션 트리 json모듈의 srl 값입니다. 이 값은 [insert navigation tree](https://github.com/goose-dev/app-first-gallery/wiki/Settings#insert-navigation-tree) 섹션에서 만든 json데이터의 srl값으로 수정해주세요. |
| app | int | 2 | 출력되는 APP모듈의 srl값입니다. [Make APP](https://github.com/goose-dev/app-first-gallery/wiki/Make-datas#make-nest) 섹션에서 만들었던 APP의 srl번로호 수정해주세요. |

#### string

기타 여러곳에서 사용되는 문자 값입니다.

| 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|
| copyright | string | Copyright 2016 Redgoose. All right reserved. | 하단 카피라이트의 문구입니다. |
| intro_title | string | Newstest | APP 첫페이지의 목록의 제목입니다. |

#### index

APP의 글 목록에 관한 설정값들입니다.

| 그룹 | 이름 | 타입 | 값 | 설명 |
|-----|-----|-----|-----|-----|
| count | newstest | int | 10 | 첫페이지에서 한페이지에 출력되는 글 갯수입니다. |
| count | nest | int | 10 | 특정 둥지에서 한페이지에 출력되는 글 갯수입니다. |
| count | pageScale | int | 4 | 페이지 네비게이션에서 페이지 번호의 갯수입니다. 다음 `print_paginate` 항목이 켜져있으면 의미가 있는 값입니다. |
|  | print_paginate | boolean | false | 목록 아래에 페이지 네비게이션을 노출합니다. |
|  | print_moreitem | boolean | true | 목록 아래에 더보기 버튼을 노출합니다. |



### insert navigation tree

이번에는 App에서 사용하는 Navigation을 설정하기 위하여 JSON모듈에 데이터를 넣어줍니다. json을 등록하면 srl값을 preference에서 `srl > json_gnb` 항목의 값을 수정해서 연결해주시면 됩니다.
다음 json 소스를 이전 insert preference 섹션과 같은 방식으로 넣어주시면 됩니다.

```
{
	"gnb": [
		{
			"name": "Gallery",
			"url": "#",
			"children": [
				{
					"name": "Gallery-1",
					"url": "/index/gallery-1/"
				},
				{
					"name": "Gallery-2",
					"url": "/index/gallery-2/",
					"children": [
						{
							"name": "Gallery-2-1",
							"url": "/index/gallery-2-1/"
						},
						{
							"name": "Gallery-2-2",
							"url": "/index/gallery-2-2/"
						}
					]
				}
			]
		},
		{
			"name": "External-Link",
			"url": "#",
			"children": [
				{
					"name": "Naver",
					"target": "_blank",
					"external": true,
					"url": "http://naver.com"
				},
				{
					"name": "Google",
					"target": "_blank",
					"external": true,
					"url": "http://google.com"
				}
			]
		}
	],
	"profile": [
		{
			"name": "About",
			"url": "/page/about/"
		},
		{
			"name": "Page",
			"url": "/page/test-page/"
		}
	]
}
```

#### Link guide

goose의 컨텐츠를 불러오는 링크의 규칙은 다음과 같으며 아래 표를 참고해주세요.  
`/{action}/{param1}/{param2}/`

| action | param1 | param2 |
|-----|-----|-----|
| index | nest_id |  |
| index | nest_id | category_srl |
| article | article_srl |  |
| page | html filename |  |



### Make page

일반 페이지를 추가하려면 `{APP}/pages/page/` 경로에서 html파일을 만들어주면 됩니다. 그리고 링크는 `{APP}/page/{filename}/`형식으로 링크를 사용할 수 있습니다.  
about.html 파일이 예제로 만들어져 있으니 소스를 참고하여 원하는 페이지를 만드시길 바랍니다.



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

index.user.php 소스에서 `$srl_json_pref`값은 [insert preference](https://github.com/goose-dev/app-first-gallery/wiki/Settings#insert-preference) 섹션에서 등록한 json모듈의 데이터의 srl값으로 수정해주세요.