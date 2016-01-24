설치를 하고, 데이터가 올라와 있다고 바로 사용할 수 있는것이 아닙니다.  
App이 돌아갈 수 있도록 Goose에 있는 설정과 맞춰줘야할 필요가 있습니다. 가장 중요하고 해야할 일이 많고 알아야할 것들이 많은 섹션입니다.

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

## 