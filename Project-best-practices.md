To showcase code choices for employers and students I have documented some recent highlights:

## React.js sample code

1. [Component lifecycle methods](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/exploreVideo/components/searchBar.jsx#L34)
    * UI allows the sort order to be changed causing React components to update

## ES2017 sample code

1. [Flat promise chain](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/index.js#L34)
    * Avoid deep nesting anti-pattern
1. [Curried function](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/index.js#L22)
    * Avoid too many arguments
1. [Environment variables](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/index.js#L14)
    * Avoid revealing secrets in public repository
1. [Async and many promises](https://github.com/danactive/history/blob/df45409149868a29c7208988416d648b84269dbd/plugins/album/lib/dropbox.js#L44)
    * Avoid blocking code

## CI

1. Unit tests for ES2017 and React.js run for every commit and pull request [Linux and Windows CI badges](https://github.com/danactive/history/blob/master/README.md#project-status)
    * Avoid breaking existing behaviour
1. Follow best practices with CI services such as [Code Climate and Better Code badges](https://github.com/danactive/history/blob/master/README.md#project-status)
    * Avoid committing buggy code