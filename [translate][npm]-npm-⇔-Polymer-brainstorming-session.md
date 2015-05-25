작성자: Laurid, Addy, Mat Scales

아래 사이트 참고
https://github.com/npm/npm/wiki/npm%E2%87%94Angular-brainstorming-session

**npm에서 Polymer 사용시 고려해야 할 우선적인 문제들:**

* **flat directory 구조 필요.** HTML import는 이미 알려진 패키지가 아니다. 각 패키지는 올바른 경로를 얻기 위해 규칙이 필요하다.
* Laurie와 Rob의 마지막 대화에서 npm 설정은 설치단계 후에 풀어보자고 제안했다. 현재의 생각? Isaac의 생각은 거기서부터 시작되었다.
* 스코프는 왜 안되지? (Laurie는 스코프는 전혀 여기서 도움이 안 된다고 동의했다. 좋군!)
종속성이 브라우저 컨텍스트에서 사용되는지, 서버 컨텍스트가 사용되는 패키지의 속성인지 여부는 패키지가 아닌 것에 달려있다.
lodash를 예로 들어보자. 우리는 lodash의 브라우저 버전이나 lodash의 서버 버전을 가지는 것을 원하지 않는다.
우리는 단지 lodash가 서버나 브라우저 컨텍스트(혹은 둘다)에서 사용될 경우에 지정하는 것을 원한다.
우리는 브라우저의 종속성이나 범위가 이 모든 문제를 해결하지 못한다는 것을 알기에 또 다른 종속성 해결 알고리즘이 필요하다.
* **해결은 패키지로 인식되고, Polymer 요소를 위해 이상적인 설치와 함께 작동한다.**
* **네임스페이스 오염 우려** - scoped된 패키지가 이에 얼마나 도움이 될까?

## 2. package.json에서 '브라우저 의존성'의 명시적 의미

> node module로 선언하고, 설치 후 단계를 필요로 하는 일은 우리가 생각하는 것보다 더 많은 마찰을 일으킬 것이다. 여기에서 browserDeps는 전면에 의미가 있다. 그러나 Laurie는 아마 여기서 dep이라는 지옥을 맛보게 될지도 모른다. 여러겹으로 중첩된 패키지? 상위레벨 패키지에 어떻게 다시 설치하지? 이상적인 시나리오는 프로젝트 안에서 다른 종속적인 그래프들과 연결되지 않는  그래프이다.

폴리머 요소와 웹 구성 패키지는 전용 브라우저에서 사용될 코드를 제공하는 경향이 있다. 서버 단과 클라이언트 단에 대한 두 클래스를 어디에 서술할지는 Angular에서 제시한 usecase와 유사하다. 여기에서 우리는 browser 종속성에 대한 욕망을 공유하게 된다.(어느 정도 수준에서 사용자가 직면한 경고들에 대해서는 설치 가능한 deps 분야)

```js
{
  "name": "my-polymer-app",
  "version": "1.0.0",
  "devDependencies": {
    "vulcanize": "^0.20.1"
  },
  "browserDependencies": {
    "paper-elements": "^0.5.0",
    "core-elements": ^0.5.0" 
  }
  ...
}
```

### 관련 내용

Angular는 node_modules 디렉토리의 형제 레벨과 직렬화 되어 있는 평면 종속성 트리로 만들어지는 browser_module이라는 새로운 디렉토리를 제안했다. (Laurie가 예상하는 실제 동작) - 설명 : npm의 레지스트리 및 사이트 팀이 Laurie에게 보고한다.
CLI team은 이 커뮤니티에 책임이 있다. 클라이언트 단이 npm을 통해 패키지를 처리할 수 있는 tool을 만들기위해, 우리는 파일 시스템 위에서 직렬화된 평면 종속성 트리가 필요하다. 현재의 node_modules 디렉토리의 경우에는 플랫하진 않지만 node.js 종속적인 트리구조의 직렬화된 표현법을 가지고 있기 때문에 이는 browser 종속적을 위한 스토리지에 적합하지 않다.

### 다른 노트

npm@3 에러는 뭐지? 호환되지 않는 패키지에서 기본적으로 발생하는 에러? 

심지어 npm@3의 전체적으로 중복을 제거하고 나서도, 각각의 종속성은 빌드나 workflow 도구 같은 의존성에 사용될 수 있다. 브라우저 종속성이나 정상적인 종속성을 보장할 몇 가지 장치는, 런타임이나 컴파일러에서 종속성에 좌절감을 느끼는 템플릿 엔진 같은 사례를 커버 할 수 있도록 동기화된다.

> Laurie: 3에서의 전체적으로 중복을 제거하는 것은 좋은 생각이다. 윈도우 수정. 이런 다른 문제를 해결하는 능력이 우연히 나타난다. 계속해서 버전 충돌이 나는 두 모듈을 가질때 까지 평면 deps를 수정하자. 만약 상위 레벨에서 무엇이든 필요로 하는 모듈이 있다면, 그건 분명 중단될 것이다. 또한 만약 복구 불가능한 오류 상태에 대한 아이디어를 좋아한다면, 유익한 시간일 것이다. 우리는 이 문제를 해결할 수 있는 상위 레벨의 dep 해법이 필요하다.

> 어떤 프롬프트? Laurie: 사용자가 보고, 상호작용 한다는 가정하의 위험성. 그들은 w/o 브라우저 context에서 설치된 선택적인 웹 구성요소 dep을 가지고 있다. 또한 이는 완전히 중단될 수도 있다. 대화형 프롬프트는 다른 context에 비해 썩 좋지 않다. N레벨 아래 dep의 원초적인 문제. 상위 레벨에서 해결되는 것은 더 감각적인 default처럼 보여야 한다. symlink의 V10. v1을 윈한다면 아래의 트리에서 자세히 참조하라. 만약 v1을 필요로하는 10이 괜찮은 것으로 밝혀지면, 당신은 root에 아무것도 변경할 필요가 없다. 최소한 성공을 위한 메커니즘 정도는 가지고 있다.


## 3. separate install flow for client side

In Polymer land, we're being conservative with our approach to ES6 (for now) to avoid introducing additional tooling overhead to our userbase. That said, we are generally interested in support for client-side modules having a separate workflow with its own semantics. We're interested in transpilation steps having first-class support in packages, but mandating browser modules be written in ES6 might make things tricky. Addy shares concern that Forrest had about freezing out legacy module users in the short-term.

> Laurie is on the same page. Baking in a transpilation step can be done in userland. On the wish list for now is a CDN-ified product where you can publish your module and they will make it available in multiple formats. Use whichever is convenient to you. (This reminds me of the dialect feature in Angular's proposal).

## 4. separate browser-development lifecycle

> Allow packages for frameworks like Angular or Ember to specify a transpilation, minification, or bundling steps (for example -- work would be necessary to figure out the correct set of hook points). Keep those points undefined and undocumented for a while so we have freedom to decide on which approach works the best in practice.

> Laurie: the existing infra for this today is probably sufficient. NPM is trying to avoid adding too many things that are configurable. Increases the bar for learning. Probably going to avoid adding new lifecycle points due to complexity. Better way would be to turn npm into an API so you can ignore the things you don't want.

## Notes

* 3 actually makes some UX improvements. We have a progress bar now! 2 was procedural but helps with the user woes of not knowing how long something is going to take. 
* Also on the wish-list: from MS was the idea of at least some OS-sensitive install process. So, if you have binaries installing from Windows instead of downloading the packages and running compilation steps you just get the right binaries instantly. Run the VMs in the sky doing the work.
* Current timeline for 3: felt like its 2 weeks out for a while. Ripped out the installer and changed it completely. Every edge-case is coming back because the installer doesn't know why it did that so we're reimplementing a lot. Maybe a month or two for a beta. 
* 2 has issues around ember-cli and yeoman given these tools try to run npm in parallel with itself. 3 helps a lot there because it works out in advance what its going to do there and whether its going to be troublesome. Cache operations are a TODO but will be atomic. We think they'll get rid of 99% of the issues we see there. 3rd thing likely to do is turn npm into more of an API. This is at least 6 months away.
* Icon assets: 
* JSPM: useful and clear declaration of use-cases not approached by npm. Whenever someone creates things like this helps inspire. The custom resolvers in JSPM are pretty clever and hard to get right.
* Statements (open) about the narrow set of issues library authors care about is useful to npm. Helps us understand where we think we agree on that might not be the case.
* Ideal is still solving problems in userland and npm potentially absorbs it if the solution is the right one.

Publishing a thing that explicitly has a problem with X?

> Mat: During publish, npm says that it has an issue with dep X. Laurie suggests npm is permissive, extremely so. They would likely never prevent publishing due to this type of restriction. 

## Ecosystems and gold standards

One of the way they're trying to introduce restrict-ness is Ecosystems. Have a test that is run against a module. Will install on Windows for example. No way of knowing in advance today if something is going to break on a particular platform. Allows ES6? Will work with HTML Imports? Whatever programatically decided. Addy: examples for filters? Registry2 has a module that can take a module as input and can return yes or no. Any subset of the registry. Addy: We could easily use this for https://github.com/webcomponents/gold-standard/wiki. Laurie to send over examples of filters.