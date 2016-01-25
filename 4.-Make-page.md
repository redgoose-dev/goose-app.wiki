일반 페이지를 추가하려면 `{APP}/pages/page/` 경로에서 html파일을 만들어주면 됩니다.  
링크는 `{APP}/page/{filename}/`형식으로 링크를 사용할 수 있습니다.

about.html 파일이 예제로 만들어져 있으니 소스를 참고하여 원하는 페이지를 만드시길 바랍니다.


페이지의 기본 소스는 다음과 같습니다. (반드시 이 규격을 따라야 할 필요는 없습니다.)

```
<section class="wrap page">
	<header class="headding">
		<p class="location">
			<span>{PAGE_GROUP}</span>
			<span>{PAGE_NAME}</span>
		</p>
		<h1>{PAGE_NAME}</h1>
	</header>

	<div class="body">

		{CONTENTS}

	</div>
</section>

```