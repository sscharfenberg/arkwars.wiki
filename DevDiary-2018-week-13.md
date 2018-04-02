## Implemented missing features in `Research` area

* `Add Research Job` Component > action > mutations > api endpoints.
* implemented cronserver turn processing for research jobs - this got a bit more complicted, since numeric order and seperated research jobs and results (techLevel + 1) resulted in a few more DB updates. MongoDB BulkWrite API should make this easy.

## Storage Upgrades

* Player resources model now also includes `storageLevel`, refactored the player rules for resources.
* Added `StorageUpgrades` Component right beside the `Resource` in the Header. This shows small "pips" for each of the four resource types (= 4 storage upgrade levels).
* Click on the Resource bar in the header opens a modal window that allows construction of a storage upgrade (resources permitting), or shows the turns until construction is complete.
* Added actions > mutations > api endpoints and cronserver processing of storage upgrades.

## Updates to `Empire` area

* visibility of Planets can now be toggled, if the player has more than one star. Toggled status is persisted in localStorage.
* show short information (number of shipyards, population in system) if the star is not toggled.

## `Shipyards`

* Prepared Mongoose model and shared rules file.
* Implemented `Shipyards` as components in the `Empire` area - this is mainly for construction/upgrades and to see where the shipyards are located. This is another Icon in the list of planets, and it again opens a modal. Depending on state, you can construct or upgrade the shipyard.
* Implemented actions > mutations > API endpoints and cronserver construction of shipyards (which is the same as upgrades, as far as the DB is concerned).

## Refactoring

* Seperated common state, actions and mutations.
* Changed directory structure in `/server/routes/` so it matches the URL structure more closely.
* Modified `Header` Background-Images (less color!)
* switched Icons around again - `pdu` is now `shipyard` and we have a new noun project `pdu`.