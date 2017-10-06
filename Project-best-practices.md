This project originallay started 12 years ago as a PHP UI and back-end. Over the year I have transitioned the business logic to Node.js with Express and now on to hapi.js web application frameworks. There is still legacy code so this is a living example of how to add new features while avoiding a complete re-write due to my architectural choices to use small REST components and now the UI is being refactored to use React.js.

To showcase code choices for employers and students I have documented some recent highlights:

## React.js sample code

1. [Component lifecycle methods](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/exploreVideo/components/searchBar.jsx#L34)
    * UI allows the sort order to be changed causing React components to update

## ES2017 sample code
1. [Async and many promises](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/dropbox.js#L44)
    * Avoid blocking code

## ES2015 sample code

1. [Flat promise chain](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/index.js#L34)
    * Avoid deep nesting anti-pattern
1. [Curried function](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/index.js#L22)
    * Avoid too many arguments
1. [Environment variables](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/index.js#L14)
    * Avoid revealing secrets in public repository

1. [Dependency injection](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/dropbox.js#L39)
    * Avoid hardcoded constants

## CI

1. Unit tests for ES2017 and React.js run for every commit and pull request [Linux and Windows CI badges](https://github.com/danactive/history/blob/master/README.md#project-status)
    * Avoid breaking existing behaviour
1. Follow best practices with CI services such as [Code Climate and Better Code badges](https://github.com/danactive/history/blob/master/README.md#project-status)
    * Avoid committing buggy code

## CSS3

1. [CSS Grid to structure columns](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/exploreVideo/public/style.css#L1)
    * Avoid CSS hacks using flex box or floats