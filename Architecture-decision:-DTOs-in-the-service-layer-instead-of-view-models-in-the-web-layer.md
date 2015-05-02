I've replaced view models with DTO objects in the service layer.

Reasons:
* It makes queries/query processing layer implementation easier. Query processors (or query services in my naming convention) need to return some kind of DTOs anyway. Instead of mapping DTOs further to view models, these DTOs will be returned directly in controllers instead of view models. 
* Query processing integration tests now also test entity to dto mappings without a need to include controllers in tests. It means test code coverage will be higher (I've made deliberate decision to not test controllers layer - ROI of maintaining such tests is IMHO too low),
* Controllers layer is thinner now.

Alternative solution:
* The other option is to maintain both DTOs and View Models (and map between them in the web layer). It's good solution when view models need to contain web/view specific properties.

