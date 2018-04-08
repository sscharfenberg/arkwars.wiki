## `Shipyards`

* Prepared a basic outline of the `shipyards` section - model, rules, page and api controller, wepback entrypoint, and first rough components. You can switch between `design` and `construct` view, and the summary correctly shows the number of shipyards and available classes.

## Refactoring and cleanup

* **Refactored cache-busting strategy**: removed `html-webpack-plugin` + associates and switched to `webpack-manifest-plugin`. We now emit only a single manifest.json file, not ~10 pug templates that need to be included. Added a server template helper function that reads the manifest.json and returns the hashed filename.
* made template handlers a bit more robust so the server doesn't throw 500s if the static files are missing.
* removed `es6-promisify` since it is not needed anymore.
* removed the dropdown from the circle-dashboard link in the top - couldn't find anything to place there, user messages are not really wanted/needed.
* Shipyards can now only be installed on planets with population >= 1.