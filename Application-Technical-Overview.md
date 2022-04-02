The application is largely divided between the frontend (`client` directory) and the backend (`server` directory).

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
that describes the HTML for the component with JS mixed in using `{js_expression}`.

A lot of the components used in this application are imported from the antd (Ant Design) dependency. antd is a comprehensive React UI component library with
[excellent documentation](https://ant.design/components/overview/).
If you want to add a UI component, its best to look at the
[antd documentation](https://ant.design/components/overview/)
and find the equivalent component.

# Backend

The backend of the application is serviced by PHP scripts that are accessible on the HTTP server.
 
Two SQLite3 databases are used;
[`ljep.db`](../blob/main/server/database)
to index and store PAR spreadsheets, and
[`admin.db`](../blob/main/server/database)
to store admin related application state. 
