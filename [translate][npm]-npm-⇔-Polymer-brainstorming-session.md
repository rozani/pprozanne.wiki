작성자: Laurid, Addy, Mat Scales

아래 사이트 참고
https://github.com/npm/npm/wiki/npm%E2%87%94Angular-brainstorming-session

**npm에서 Polymer 사용시 고려해야 할 우선적인 문제들:**

* **flat directory 구조 필요.** HTML import는 이미 알려진 패키지가 아니다. 각 패키지는 올바른 경로를 얻기 위해 규칙이 필요하다.
* Laurie와 Rob의 마지막 대화에서 npm 설정은 설치단계 후에 풀어보자고 제안했다. 현재의 생각? Isaac의 생각은 거기서부터 시작되었다.
* 스코프는 왜 안되지? (Laurie는 스코프는 전혀 여기서 도움이 안 된다고 동의했다. 좋군!)
종속성이 브라우저 컨텍스트에서 사용되는지, 서버 컨텍스트가 사용되는 패키지의 속성인지 여부는 패키지가 아닌 것에 달려있다.
Whether a dependency is used in the browser context or server context is a property of the package it is used in, not of the package that is being depended on. Take lodash for example. We don't want to have a browser version of lodash and server version of lodash, we just want to specify if lodash is to be used in server or browser context (or both). We also need different dependency resolution algorithm for browser dependencies and scopes don't address this at all.
* **A resolver that is package aware and works with our ideal setup for Polymer elements**
* **Namespace pollution concerns** - how much do scoped packages help with this?

## 2. `browserDependency` denotation in package.json

> Declaring stuff as being in node_modules and requiring post-install steps would cause a little more friction than we would like. browserDeps makes sense on this front. But, Laurie feels it might intro dep hell. Multiple nested packages? Do they reinstall stuff to top-level packages? How does this work? Ideal scenario is a dependency graph that is disconnected from the other dependency graph in the project. 

Polymer elements and Web Component packages tend to ship code that is only going to be used in the browser. This is similar to the use-case presented by Angular where they delineate two classes of code - one for the server-side and another for the client. We share the desire for `browserDependencies - a field of deps that could be installed flat with some level of user-facing warnings that avoid the resolution challenges developers face today.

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

### related

Angular were proposing a new directory called `browser_modules` is created as sibling of the node_modules directory and the flat dependency tree is serialized there (Laurie expects this is how it will work in practice) - clarification: npm's registry and site teams report to Laurie. CLI team responsible to community. In order for client-side build tools to be able to process packages fetched via npm, we need the flattened dependency tree to be serialized onto the file system. Since the current node_modules directory contains serialized representation of the node.js dependency tree which is not flat, it is not suitable for storage of the browser dependencies.

### Other notes

What is the error condition story in npm@3? Error by default on incompatible packages?

Even with full deduping in npm@3, peer dependencies could be used for dependencies like build and workflow tooling. Some machinery for ensuring browserDependencies and normal dependencies are in sync could cover use-cases like Template engines, where you have runtime and compiler dependency frustrations.

> Laurie: full deduping in 3 is a good idea. Fixes Windows. Ability to fix anything else is accidental. Fixes flat deps until you have two modules that use conflicting versions in which case nests them. If you had a module requiring anything at a top level, it would break. If you like the idea of unrecoverable error conditions...you're in for a good time. We need dep resolution at a top-level that can solve this. 

> What about prompts? Laurie: dangerous to assume a user will be watching and interacting. Things have an optional web component dep getting installed in contexts w/o browser contexts and it could break them totally. Interactive prompts are not good for other contexts. Pre-historic problem of a dep n levels down. A better resolved at the top level has to look like a sensible default. V10 in at a symlink. want v1, refer to it specifically further down the tree. If it turns out 10 is fine for requiring things that need v1, then you dont need to change anything at the root. At least have a mechanism for achieving success.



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
