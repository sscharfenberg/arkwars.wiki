Improved chunk splitting by changing the old `common` chunk into a `common` chunk (shared components, rule files, time.js) and a `vendor` chunk (third party vendor libraries). This reduces the amount of bytes that have to be fetched and parsed, and it should improve caching - `common` and `vendor` chunks are included on every single page and should already be cached once you arrived at a non-trivial page.

Refactored initial application state - originally, Vue.beforeCreate asked the server for gameData via XHR. Changed this so initial state is passed from the page controller into the template/DOM, where Vue picks it up and uses it to set the state. Seperated "fetchGameData" so we can use it in API controller and page controller.

Switched svg icon spritesheets from inline in html to external files for better caching.

Changed Player Model: added `researchPriority`, to be used as a child-component of `Queue` and as API endpoint. Resource costs and effective research vary (slight diminishing returns).

Weekly dependency bump - nothing major or breaking.