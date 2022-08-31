The application is largely divided between the frontend ([`client`](../blob/main/client) directory) and the backend ([`server`](../blob/main/server)  directory).

# Frontend

The frontend of the application is a 
[client side rendered](https://stackoverflow.com/a/27291188/7789162),
and
[client side routed/single page](https://reactrouter.com/docs/en/v6/getting-started/concepts)
[React](https://reactjs.org/docs/getting-started.html)
Javascript application.

The primary pieces of the frontend lie in the
[`client/src/pages`](../blob/main/client/src/pages)
and
[`client/src/components`](../blob/main/client/src/components)
directories.

React applications are built with a collection of nested React components. The files in
[`client/src/pages`](../blob/main/client/src/pages)
describe components that are complete pages to be be displayed to the user, and the files in
[`client/src/components`](../blob/main/client/src/components)
describe components that are complex enough to warrant their own file and may be used in multple pages of the application.

This application makes use of functional React components meaning that the React components written for this application are a function that returns a React component.

### Example of a functional React component:
```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
The name of the functional component is "Welcome", it accepts properties (a JS object called "props") as inputs, and returns
[React JSX](https://reactjs.org/docs/introducing-jsx.html)
that describes the HTML for the component with JS mixed in using curly braces:`{js_expression}`.

## Antd

A lot of the components used in this application are imported from the antd (Ant Design) dependency. antd is a comprehensive React UI component library with
[excellent documentation](https://ant.design/components/overview/).
If you want to add a UI component, its best to look at the
[antd documentation](https://ant.design/components/overview/)
and find the equivalent component.

## `App` - The Top Level Component

`App`, lives in
[`client/src/App.jsx`](../blob/main/client/src/App.jsx).
It gets some configuration from the server and makes some of its own configuration for the app.

The outer most component it returns is a
[Context Provider](https://reactjs.org/docs/context.html)
to the `AppContext` context which allows lower parts of the application access some global configuration information.

The context provider has a child
[`HashRouter`](https://v5.reactrouter.com/web/api/HashRouter)
with the routes defined for each page (eg. /search -> SearchResults).

When a user goes to `http://site.domain.com/`, the `HashRouter` sees the path in the URL and chooses which page component to render based on its routes.

## SearchResults page

`SearchResults`, lives in
[`client/src/pages/SearchResults.jsx`](../blob/main/client/src/pages/SearchResults.jsx).

It uses
[`React.useEffect()`](https://reactjs.org/docs/hooks-effect.html)
to fetch search results from the backend server. The function provided to `useEffect()` will be rerun everytime the `search` variable (the search query), or the `apiRoute` is changed.

It returns a component that is largely a styled container for the `DataTable` component which handles the displaying of the search results retrieved in the `useEffect()` function.

### `onClickDownload()` - Exporting to TSV

This function is called when the download TSV button in the `Header` component is clicked.

This function:
* trims whitespace that may be in cells
* maps `is_crkn_record` to a 'Y' or 'N'
* filters out columns that are unwanted
* creates a string containing the final file contents
* calls `downloadFileToClient()` to facilitate the file creation and download

## DataTable component

`DataTable` lives in
[`client/src/components/DataTable.jsx`](../blob/main/client/src/components/DataTable.jsx).

The `DataTable` component is largely a wrapper around an
[antd `Table`](https://ant.design/components/table/).

It generates the column objects required by antd `Table`, provides column sorting and filtering.

This function:
```jsx
const onTableChange = (_pagination, _filters, _sorter, extra) =>
    setDisplayedData(extra.currentDataSource);
```
makes it so when the contents of the `DataTable` change the new contents are sent up to the `SearchResults` page component so that the contents are ready and accessible for TSV export.

# Backend

The backend of the application is written in PHP and meant to run on an Apache server. The backend consists of 3 main components:
1. An SQLite database to store the data in the spreadsheets and make it easily searchable.
2. An API that allows the frontend to receive and display the data.
3. And tests.

## Database

In the [`database`](../blob/main/server/database) folder you will find everything pertaining to the database of the system. Including the 3 database files:
1. [`ljep.db`](../blob/main/server/database) which is used to index and store PAR spreadsheet data.
2. [`admin.db`](../blob/main/server/database) which is used to store admin related application state.
3. [`lock.db`](../blob/main/server/database) which is used to store `ljep.db` related state.

In this folder you will also find migration scripts that were used to create these database files and util scripts that are used to ingest and delete data into the tables.

## API

All the API code can be found in the [`routes`](../blob/main/server/routes) folder. Any route that is admin protected will be found in the [`admin`](../blob/main/server/routes/admin) subfolder. When adding new routes be sure to look at pre-existing routes to understand how they should be setup. Generally a route will include the following steps:

1. Validate input.
2. IF ADMIN ROUTE: validate admin token.
3. Perform route operation.
4. Return response.

## Testing

All the tests for the backend can be found in the [`tests`](../blob/main/server/tests) folder. When making changes to the backend it's important to run the tests locally to ensure they all pass before pushing code to the repository. 

You can learn more about the backend testing [here](Backend-Testing).

## Dependencies

The backend has two external PHP dependencies:

1. [Simple Html Dom](https://simplehtmldom.sourceforge.io/docs/1.9/index.html) which is used to scrape the CRKN site in order to get the spreadsheets.
2. [Spout](https://opensource.box.com/spout/) which is used to read the spreadsheet data into the database.

In order to manage these dependencies [Composer](https://getcomposer.org/doc/00-intro.md#introduction) was used. These dependencies get built automatically with [GitHub Actions](./GitHub-Actions:-Automated-Testing-and-Building).