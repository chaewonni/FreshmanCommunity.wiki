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


***



# MUI 설치 안되는 오류
[npm : @mui/material](https://www.npmjs.com/package/@mui/material)
[Installation - Material UI](https://mui.com/material-ui/getting-started/installation/)

`npm install @mui/material @emotion/react @emotion/styled`

`"peerDependencies": {`
  `"react": "^17.0.0 || ^18.0.0",`
  `"react-dom": "^17.0.0 || ^18.0.0"`
`},`

## Error : MUI 설치 : npm ERR! code EPERM npm ERR! syscall mkdir
<img width="410" alt="스크린샷 2024-02-16 053421" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/534239e3-649d-4861-8a23-ca557cf90503">

일단 시작하자마자 에러가 났다 ^ㅁ^ MUI 설치가 안된다는데

### Sol 1
구글링해서 스택 오버플로우 찾아보니 React v 18이 최근에 업뎃 된 거고 아직 라이브러리들이 다 안 들어있어서 그럴 수 있다고 한다..! 
[StackOverflow - NPM error while running npm install @mui/material @emotion/react @emotion/styled](https://stackoverflow.com/questions/71718494/npm-error-while-running-npm-install-mui-material-emotion-react-emotion-styled)

`npm install @mui/material @emotion/react @emotion/styled --force`

## Error : MUI 설치 : npm WARN using --force Recommended protections disabled.
npm ERR! code EPERM

<img width="502" alt="스크린샷 2024-02-16 054152" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/d53d04f9-559c-4b12-b001-5127f5aeb83e">

? 왜 또 새로운 오류가 ㅠㅠㅠㅠㅠㅠㅠㅠ 나는 거죠 

에러 난 내용을 보면 리액트랑 버젼 호환 때문에 그런 건 절대 아닌 거 같고 내 노트북에 v3 lite (안티바이러스)가 깔려 있어서 그런 건가 싶음

**react 버전 호환 문제일 경우 에러 메시지 **

<img width="708" alt="스크린샷 2024-02-16 085701" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/8cb6ea14-842c-453a-90cb-4d2412e2ef35">

### Sol 1

[velog - material-ui 설치, 설치 오류 ](https://velog.io/@alwn/material-ui-%EC%84%A4%EC%B9%98-%EC%84%A4%EC%B9%98-%EC%98%A4%EB%A5%98)

그래도 내가 몰라서 그러는 걸 수도 있으니까 진짜 react 버전 문제라고 가정하고 

`npm install @material-ui/core --legacy-peer-deps`

를 터미널에 입력해봤는데 

<img width="590" alt="스크린샷 2024-02-16 085415" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/d1392d26-2a8c-421c-8f7a-c4bb18441a0f">

여전히 같은 결과 ㅜㅜ 역시 react 버전 문제는 아닌가보다

### Sol 2
Chat GPT 한테 물어봤는데 안티바이러스를 꺼보라고 했다 

<img width="718" alt="스크린샷 2024-02-16 182035" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/21c2cf5a-fec6-43ee-8aa8-2c441565a45a">

전혀 도움이 안되네 ^ㅁ^ 

<img width="556" alt="스크린샷 2024-02-16 182905" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/f8d0d26a-b4a9-4cba-a750-742e6832197e">

### Sol 3 

그러다가 예전에 npm start 가 폴더 경로가 잘못 되어서 실행이 안됐던 걸 기억하고 폴더 경로를 client 로 변경해서 한 번 설치 해보기로 했다

`cd client` 

`npm install @mui/material @emotion/react @emotion/styled`

<img width="456" alt="스크린샷 2024-02-16 185511" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/807d46f5-6297-4e7a-9ab0-40d538850e15">

????? 아니 이게 되네…… ㅋ.ㅋ.ㅋ.ㅋ.ㅋ.ㅋ.ㅋ..ㅋ.ㅋㅋ.ㅋ.ㅋㅋ 이번 에러는 … 2시간 걸렸다…. 너무 단순한 문제였는데 이렇게 돌고 돌아서 해결한 게 ㅜㅜㅜ

## Error : Module not found: Error: Can’t resolve ‘@mui/…‘
<img width="1048" alt="스크린샷 2024-02-16 202946" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/ff4be14b-e631-40b4-84e0-c6b1722b1c84">

import * as React from 'react';
import Box from '@mui/material/Box';
import Button from '@mui/Button';
import Typography from '@mui/Typography';
import Modal from '@mui/material/Modal';

### Sol 1

[Stack Overflow - Module not found: Can't resolve '@mui/material/utils' : (v5, which included a name change.)](https://stackoverflow.com/questions/69429172/module-not-found-cant-resolve-mui-material-utils-v5-which-included-a-na)

[Module not found: Can't resolve '@mui/material' [Solved]](https://bobbyhadz.com/blog/react-module-not-found-cant-resolve-mui-material)

[tistory - Module not found: Can't resolve @mui/material 해결!](https://playtowin.tistory.com/1)

전혀 해결되지 않는다 ㅜㅜ

### Sol 2

동아리 언니한테 도움을 요청했는데 MUI 써본 적이 없지만 @mui/box 나 @mui/button 이런 것도 있는지 확인해보라고 했다

<img width="632" alt="스크린샷 2024-02-16 204225" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/cf11ca48-0f5a-4f14-a550-dd3f01bab58e">

근데 그런 건 없다고… 뜨네

### Sol 3

생각해보니까 Box 가 @mui/material 하위인 것 같은데? 

`import * as React from 'react';
import Box from '@mui/material/Box';
import Button from '@mui/material/Button';
import Typography from '@mui/material/Typography';
import Modal from '@mui/material/Modal';`

코드를 변경하고 Line 20:18에 style 을 삭제했다 

<img width="1275" alt="스크린샷 2024-02-16 204712" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/0004f108-be09-4ce2-a045-f0773da52dbe">

에러 없음! 

하 ㅜㅜ 멍청하면 몸이 고생한다더니… 진짜네

---

# 로그인 구현 error
<img width="797" alt="스크린샷 2024-02-22 204718" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/fc87368d-c4d2-42a7-a9be-9b0da138f347">

살려줘

## export 'Login' (imported as 'Login') was not found in './components/login/Login' (possible exports: default)

- Login.jsx
<img width="546" alt="스크린샷 2024-02-22 204803" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/6b9efee0-51b3-4438-bd97-6c4887d38cc7">


- App.jsx

<img width="606" alt="스크린샷 2024-02-22 204838" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/0e708161-4be2-495a-842b-1bf5bcda9278">

### Sol 1 

App.jsx에서 Login 을 import 해 올 때 파일 주소를 수정했다 

<img width="516" alt="스크린샷 2024-02-22 204904" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/1669e6af-46a1-429e-9351-7076d565c50c">


<img width="1268" alt="스크린샷 2024-02-22 204919" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/b6c1a40f-e126-4f0e-861e-801bcc6ae755">
어라... 아닌가


새로고침 해보기
<img width="1280" alt="스크린샷 2024-02-22 204949" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/7584c80e-c1cd-4167-85c9-654801e7aabf">
화면이 전부 날라가다... 


### Sol 2
이젠 에러 나면 맨날 하는 거 ㅎ.ㅎ 
`node_modules` 삭제 `package-lock.json` 삭제 `npm i`

그대로 ㅜㅜ

### Sol 3
노트북 다시시작하고 깃허브에서 다시 클론해오기

그대로...ㅜㅜ

### Sol 4 [해결!!!]

<img width="1009" alt="스크린샷 2024-02-22 203504" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/b1139d1e-2b67-4643-8a68-ece61c75bc98">

![stackoverflow - useNavigate() may be used only in the context of a <Router> component](https://stackoverflow.com/questions/70491774/usenavigate-may-be-used-only-in-the-context-of-a-router-component)

오류가 난 index.js 를 확인해보니 <Login/> 이 렌더링 되고 있었다 ㅜㅜ 


<img width="785" alt="스크린샷 2024-02-22 204638" src="https://github.com/chaewonni/FreshmanCommunity/assets/125551867/61e7aeaf-63ca-4ce7-bb97-e0674a97f03e">


이게 되다.... 
