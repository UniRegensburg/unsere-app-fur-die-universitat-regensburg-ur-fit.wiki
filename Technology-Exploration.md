UI Frameworks
---
[**Material Web Components**](https://material.io/develop/web)
- lightweight
- built for mobile
- suffisticated

[**Material Components for Preact**](https://material.preactjs.com/)
- lightweight
- should be smooth sailing with preact framework

[**UIKit**](https://getuikit.com/)
- lightweight
- very clean design
- unopinionated design (not android or ios like)

[**Framework7**](https://framework7.io/)
- loads of features
- clean design
- not used in big projects (where is the catch?)

[**Onsen**](https://onsen.io/)
- not a lot of features

[**Ionic Framework**](https://ionicframework.com/)
- cross plattform ui toolkit
- does more than we need

Frontend Helpers
---
[**PWA Helpers**](https://github.com/Polymer/pwa-helpers)
- useful functions to avoid boilerplate code

[**Lodash**](https://lodash.com/)
- the all and mighty

[**RxJS**](https://rxjs-dev.firebaseapp.com/guide/overview)
- Library for composing asynchronous and event-based programs by using observable sequences
- helper um den Umgang mit Events und Asynchronem Verhalten

Frontend Javascript
---
[**Preact**](https://preactjs.com/)
- React but super lightweight (80% lighter and 20% faster)
- Very good PWA support

[**React**](https://reactjs.org/):
- widely used
- declarative
- built in reactivity
- template and js in one file
- good PWA support

[**Vue3**](https://vuejs.org/):
- gaining popularity
- declarative
- built in reactivity
- template and js seperate or together in one page

[**Angular**](https://angular.io/)
- likely too complex for us, more functionality than we need
- probably good PWA support

[**Polymer (aka Lit-Element)**](https://www.polymer-project.org/)
- good PWA support
- based on web-components approach
- lightweight

Frontend state management
---

[**Redux**](https://redux.js.org/) for React
- global state for the client
- ensures one way data flow for the client application
- integrates nicely with frontend framework
- likely to much for us

[**redux-zero**](https://github.com/redux-zero/redux-zero)
- funktioniert sehr ähnlich zu Redux
- ist allerdings deutlich kleiner
- funktioniert etwas anders als Redux und sollte grundsätzlich einfacher nutzbar sein
- konzipiert für preact

[**Vuex**](https://vuex.vuejs.org/#what-is-a-state-management-pattern) for Vue
- redux implementation for vuejs

Web-Gateway (not official lingo)
---

[**preact-router**](https://github.com/preactjs/preact-router)
- simple rounting for preact components
- can connect pract components with the address bar

[**service-worker**](https://web.dev/)
- läuft permanent im Hintergrund
- interagiert mit Cache und Smartphone-Systemen

[**Workbox**](https://developers.google.com/web/tools/workbox)
- library implementing best-practices for caching and routing strategies
- toolbox for service-worker

Web-Protocol
---
Web-Sockets with [**socket.io**](https://socket.io/)
- support server <-> client push and pull
- supports rooms (used to keep consistency across multiple clients)

Backend
---
[**Elasticsearch**](https://www.elastic.co/elastic-stack)
- DocumentDB storage (JSON based)
- automatically creates inverted index and other searchable data structures for search and filtering capabilities
- scales sufficiently + fast
- open source

[**MongoDB**](https://www.mongodb.com/try/download/community)
- standard document database
- supports filter and indexing
- search support is unclear

[**Graph Database**](https://neo4j.com/)
- very scalable
- futureproof
- models relationships between data directly (useful for recommendations, events, stats, gamification)

[**Redis**](https://redis.io/)
- very fast (in RAM database)
- powerful Key-Value store
- many different datatypes

Language
---
[**Typescript**](https://www.typescriptlang.org/)
- Superskript for javascript 
- Stronger typing for javascript
- improves ide suggestions

Testing
---

[**Mocka**](https://mochajs.org/)
- JS test framework für nodejs (alternative for jest)

[**Chai**](https://www.chaijs.com/)
- assertion library (syntax for testing kind of)
- should work nicely with mocka

[**preact-jsx-chai**](https://github.com/developit/preact-jsx-chai)
- extends chai with support for JSX (this is how we write html templates)
- extends chai for suppurt of preact components

[**Jest**](https://jestjs.io/)
- Js test framework (alternative for mocka)

[**jest-preset-preact**](https://github.com/preactjs/jest-preset-preact)
- preset containing all required configuration für preact

[**Puppeteer**](https://github.com/puppeteer/puppeteer)
- headless chrome browser
- can be used for UI-Testing

Tooling
---
[**Lighthouse**](https://developers.google.com/web/tools/lighthouse/)
- tool for monitoring website performance

[**markable**](https://maskable.app/)
- tool for generating icons

[**pwa-asset-generator**](https://github.com/onderceylan/pwa-asset-generator)
- can gereate assets for pwa manifest file

[**create-react-app**](https://create-react-app.dev/)
- create ready-to-go react project

[**preact-cli**](https://preactjs.com/cli)
- create ready-to-go preact project