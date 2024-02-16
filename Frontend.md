# npm start - 컴파일 안되는 오류  
## npm start Missing script : ‘start’ 
<img width="572" alt="스크린샷 2024-02-15 080101" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/a5005287-797e-4fc6-9afe-4cdf243c519e">

리액트를 키려고`npm start` (yarn은 아직 안 써봄) 를 쳤는데 갑자기 Missing script : ‘start’라는 오류가 떴다..

멘토님이랑 초기 세팅 및 파일 리팩토링까지 마치고, `git pull`해서 로컬에 파일들을 다 다운 받아 놓은 상태인데 갑자기 오류가 났다;;;

### Sol 1 
[github - 누락된 스크립트 해결하기 ](https://github.com/leejanghe/Today-I-Learned/blob/master/Err/npm_err_%EB%88%84%EB%9D%BD%EB%90%9C_%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8_%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0.md)

> package.json 파일의 "scripts"개체에 start 스크립트를 추가 하고 다시 npm start를 하면 잘 해결 됩니다!!!

라고 이 분 깃허브에 적혀있는데 이미 package.json 파일이 존재하니까 저 부분만 추가해보기로 한다

어 근데 내 package.json 파일에 들어가보니 이미 존재한다 …

<img width="434" alt="스크린샷 2024-02-15 080549" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/c297418c-d100-42c9-b1ae-e120f3341a5f">

### Sol 2
비슷한 오류를 해결한 분이 있는지 구글링 하다가 마주한 인프런
[인프런 - npm start 가 되지 않을 때 어떻게 하나요? ](https://www.inflearn.com/questions/622441/npm-start-%EA%B0%80-%EB%90%98%EC%A7%80-%EC%95%8A%EC%9D%84%EB%95%8C-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%98%EB%82%98%EC%9A%94)

<img width="384" alt="스크린샷 2024-02-15 080950" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/ed9e2afb-8cac-4ce7-aa89-8063e227a5ab">

폴더 경로에서 실수가 있는 경우가 있다고 한다..! 

폴더 경로를 전체에서 client로 변경하고 다시 `npm start`

<img width="284" alt="스크린샷 2024-02-15 081033" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/69f50ec6-22ac-424f-95f2-c6df3e04cfa9">

오오 실행이 되는 거 같은데??

## cannot find module ‘react’
<img width="531" alt="스크린샷 2024-02-15 081227" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/67e56b48-824d-4ecd-b3fc-362d2ef07709">

제발 정신 차려 주세요…

이번에는 리액트 모듈이 없다는 오류가 뜨기 시작했다

분명히 오류 하나 해결한 줄 알고 좋아했는데 바로 새로운 오류가 뜨네;;

### Sol 1
구글링 하다가 이 오류를 다룬 티스토리 게시글을 발견했다  
[tistory - [REACT] Error : cannot find module error 해결 ](https://nitpick92.tistory.com/20)

> 명령어로 캐시를 삭제
> 
> 
> `npm cache clean --force`
> 
> node_modules 폴더 삭제
> 
> package-lock.json 파일 삭제
> 
> 재설치
> 
> `npm install`
>

며칠 전에 ChatGPT가 알려준 그대로 따라했다가 오류가 더 심각해진 이후로 아무거나 삭제하고 재설치하는 일은 지양하기로 했다… 

100% 동일한 오류가 아니라면 괜히 잘못 건드렸다가 아무것도 실행이 안될지도;;

구글링 하는데 계속 비슷한 솔루션이 나온다…! 이 정도면 한 번쯤은 시도해봐도 좋을지도?


[velog - [오류] node:internal/modules/cjs/loader:959 throw err;](https://velog.io/@ovzip/%EC%98%A4%EB%A5%98-nodeinternalmodulescjsloader959-throw-err)

> 검색을 해 보던 도중 `package-lock.json` 뿐 아니라 `node_modules` 파일도 지운 후 `npm install`을 해 보라는 글을 보았고 두 개 모두 지운 후 `npm install`을 했더니 잘 작동되었다.
> 
> 
> 결론적으로 module 관련 오류가 생긴다면 `package-lock.json`과 `node_modules`를 다 지워 보자.
> 
> ```
> // package-lock.json과 node_modules 폴더를 삭제한다.
> $ npm install (혹은 npm i)
> $ npm run start (혹은 작성한 스크립트에 맞게 실행)
> ```

<img width="101" alt="스크린샷 2024-02-15 082835" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/1fac6605-6528-430c-9b2c-db0c28050036">

일단 내 디렉토리에는 node_modules 파일은 없고, package-lock.json 파일만 존재하는 걸 확인했다

안전빵으로 npm cache clean --force 를 시도

<img width="245" alt="스크린샷 2024-02-15 083056" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/a599ab20-e71f-4aad-a809-eda034af299e">

뭔가 막혀있는 건지 명령이 안 먹네… 직접 `package-lock.json` 파일을 지워야겠다 

그리고 바로 `npm start` 해봤는데 안돼서 위에 벨로그 글 그대로 `npm i`로 다시 설치했다

<img width="837" alt="스크린샷 2024-02-15 083524" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/61c7bab8-966e-44fb-a836-684cdd6ceb86">

그리고 다시 `npm start`….

어 되네?:?

## Expected linebreaks to be 'LF' but found 'CRLF' linebreak-style

<img width="541" alt="스크린샷 2024-02-15 083842" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/b25498d1-e790-4784-bff9-fd1b8d35685f">

아니 또다른 오류가 ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ 하ㅏㅎ 

또 eslint다 이틀 전에도 eslint 때문에 4시간인가 5시간 동안 에러 해결하고 있었는데… 왜 또 너니…

그래도 최소한 이제 컴파일은 되고… line 만 다르지 다 같은 오류인 것 같아서 그렇게 화가 나지는 않네요 ^ㅁ^

### Sol 1 (해결!!)
티스토리를 참고했다 

몇 가지 솔루션들이 있었는데

[tistory - Expected linebreaks to be 'LF' but found 'CRLF' 오류 관련](https://do-study.tistory.com/68)

[tistory - [Javascript] error  Expected linebreaks to be 'LF' but found 'CRLF'  linebreak-style 해결 방법](https://effortguy.tistory.com/140)

가장 전체 설정에 영향이 적게 갈 것 같은 첫 번째 거부터 해보기로 했다

(이랬는데 사실 영향 제일 큰 거면 어떡하지…)

> eslintrc.js 파일의 rules에 'linebreak-style'을 0으로 하는 설정을 추가하는 것으로 해결했다.
> 
> 
> 
> `module.exports = { 
>  .... 
>  rules: { 
>  'linebreak-style': 0, 
>  .... 
>  }
>  }`
> 

난 json 파일이니 .eslint.json 파일의 `rules`에 `"linebreak-style": 0,` 를 추가했다

<img width="380" alt="스크린샷 2024-02-15 085624" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/7bf8ef23-7b99-4727-80e0-b0896745b65c">

성공~!~! 이번 에러들은… 픽스하는 데에… 2시간 걸렸다 ㅜ 

근데 가끔은 코딩보다도 에러 픽스가 재밌음 ㅎ.ㅎ














