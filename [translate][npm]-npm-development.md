이 페이지에는 npm 개발환경 세팅을 위한 내용이 포함되어 있다.

### 시작하기

    git clone git://github.com/npm/npm.git
    cd npm
    make link

npm 명령어는 이제 체크아웃한 작업 복사본을 가리킨다.

### 만약 작동하지 않는다면, 이렇게 해라:
```sh
git clone git://github.com/npm/npm.git
cd npm
make uninstall # or sudo make uninstall
make install # or sudo make install
npm link # or sudo npm link
```
/via [dscape][1]
[1]: https://twitter.com/#!/dscape/status/155026526470021120

### 그리고, npm에 종속되는 모듈 개발을 위해:

```
19:22 dtrejo: how do you usually develop one of your own modules that npm depends on?                                                        
19:22 dtrejo: (and test that it works w/ npm at the same time)                                                                               
19:27 isaacs: dtrejo: i write a test for it, then i make it pass that test, then i install it in npm and make sure it fixes the bug in npm.  
19:28 isaacs: dtrejo: as if i'm 2 people, one consuming from the other                                                                       
19:28 isaacs: dtrejo: occasinally, i'll just develop it in npm/node_modules first.                                                           
19:28 isaacs: dtrejo: oh, also, i have ~/dev/node_modules where all my node programs live.                                                   
19:28 isaacs: dtrejo: so i can require("foo") any of my things                                                                               
```

### boolean을 설정하는 쉬운 방법 (e.g. npat=true)
npat은 true가 될것이다:

    npm install gss --npat 

다른방법은 다음과 같다.
    
    npm install gss --npat=true
    npm install gss --npat=false

### 쉽게 node debugger를 작동하자.
    node debug $(which npm) install gss