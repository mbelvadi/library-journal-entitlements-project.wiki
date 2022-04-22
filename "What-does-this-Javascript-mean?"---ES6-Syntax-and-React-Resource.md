This is a simple resource to help you identify language features that are used in this project's codebase.

## MDN - The Best Reference

For general Javascript referencing, **there is no better resource than [MDN](https://developer.mozilla.org/en-US/).**

You can use the site to navigate the documentation, or append 'MDN' to your Google searches.

You will have to know roughly the name of the thing you're looking for. But, once you know the name, MDN will have all the answers you could ever want.

## Arrow Functions `() => {}`

```jsx
// Instance 1
() => {}; // unnamed, "anonymous" arrow function

function namedFunc(){}; // named, non-arrow function

// Instance 2
const func = (var) => {
    console.log(var);
};

// is equivalent to:
const func = function(var) {
    console.log(var);
};

// Instance 3
// don't use this; the function variables can be reassigned
let func = (var) => {
    console.log(var)
}

func = (newArgument) => { differentBehavior(); } // valid; now calling func will behave differently
```

This is Javascript shorthand for a function, known as "arrow functions".

In the first instance, we are creating an anonymous function that accepts nothing and executes nothing. You will often see anonymous functions used as parameters when calling other functions.

In the second, we are using the shorthand to define a function by using the characters `=>` instead of typing out "function".

In the third instance, we define a named function similarly to the second instance, however, the named function is just a function object and can be reassigned to be a different function. Most of the time this is not desired. More on `const` in [`const` vs `let` vs `var`](#const-vs-let-vs-var).

[Arrow Functions on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions). 

## React JSX - "Why is there HTML in my Javascript?"

```jsx
  const mapLinkToButton = (link) => {
    return (
      <div>
        <Button type='link' key={link} onClick={() => downloadFile(link)}>
          {link}
        </Button>
      </div>
    );
  };
```

As part of React, JSX is an extension of Javascript syntax to allow the expression of HTML elements. It also allows you to pass Javascript expressions to them as properties.

These HTML expressions become React components under the hood.

In this example, we have a Javascript function that returns a React component in the form of JSX.

You can see in the properties 'key' and 'onClick', we are using `{}` curly braces to evaluate Javascript inside the HTML expression. `onClick={() => downloadFile(link)}` assigns an arrow function to the property 'onClick'. 

[React Docs on JSX](https://reactjs.org/docs/introducing-jsx.html).

## React `useEffect()`

```jsx
React.useEffect(
  () => {
      // do stuff
  },
  [variableName] // dependencies array
);
```

The `useEffect()` function, or "hook", accepts a function and an optional array of "dependencies".


It behaves differently based on the dependencies array:

* If the dependencies array contains variables, the provided function will run every time any of their values change

* If no dependencies array is provided, the provided function will run every time the component is rendered

* If the array is empty, `[]`, the function will run once when the component is constructed

[React docs on "Using the Effect Hook"](https://reactjs.org/docs/hooks-effect.html).

## Ternary Operator `? :`

```jsx
const envAppRoute =
process.env.NODE_ENV === 'development'
  ? `http://localhost/library-journal-entitlements-project/server/routes`
  : `${data.appRoute}/routes`;
```

The ternary operator is a shorthand if statement.

If the statement, `process.env.NODE_ENV === 'development'` is true, then the whole expression evaluates to what follows the `?`; if the statement is false, the whole expression evaluates to what follows the `:`.

[Ternary Operator on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator).

## `const` vs `let` vs `var`

`const` declares a variable that cannot be reassigned in the local scope.

**Important Note**: declaring a variable with `const` **DOES NOT MAKE IT IMMUTABLE**. It only prevents reassignment.

```jsx
const myList = [0, 1, 2];
myList.push(3); // valid. the list will be mutated
myList = [4, 5, 6]; // invalid. reassignment of const variables is not allowed
```

`let` is equivalent to `const` except it allows reassignment.

`var` declarations make the variable of global scope. Global state is frowned upon, inconsistent, and should almost never *need* to be used. If you feel you need to introduce global state that would indeed be useful to have accessible in multiple parts of the app, put it in and access it via the "AppContext" [React Context object](https://reactjs.org/docs/context.html).

We recommend you use `const` until you find out you need to reassign the variable. If you do have to reassign, please use `let` and never `var`.

## Destructuring `{ var1, var2 } = getObject();`

```jsx
// 1
const { style, apiRoute } = React.useContext(AppContext);

// equivalent to : 
const result = React.useContext(AppContext);
const style = result.style;
const apiRoute = result.apiRoute;

// 2
// can also assign to differently named variables
const { style: myStyle, apiRoute: myApiRoute } = React.useContext(AppContext);

// equivalent to : 
const result = React.useContext(AppContext);
const myStyle = result.style;
const myApiRoute = result.apiRoute;

//3
let variable = null;

({variable} = object);
```

Destructuring is a shorthand for assigning the contents of an object to one or more local variables.

In the first instance, we see that we can grab the property values from an object and use them to initialize new local variables of the same name as the object properties.

In the second instance, we see that we can name our local variables differently and express which local variable will be initialized with the property value.

In the third instance, we can see that we can also use destructuring to assign to a preexisting variable, but this requires wrapping the expression in `()` parentheses.

[Destructuring on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#object_destructuring)


## React `useState()`

```jsx
const [fileLinks, setFileLinks] = React.useState([]);
```

This project uses functional components and hooks as opposed to a typical object oriented approach. This affects how we change state.

When calling `React.useState()`, two objects are returned. One is the variable that will hold the current state, and the second is a function to update the state.

As a parameter, you give `React.useState()` an initial state for the variable, eg. an empty array `[]` in the example above.

When calling the returned function to update the state, you pass the new value for the variable as a parameter.

[React `useState()` docs](https://reactjs.org/docs/hooks-state.html).

## `async` and `await`

```jsx
const getFileLinks = async () => {
    const data = await (await fetch(`${apiRoute}/list-files`)).json();
    setFileLinks(data);
};
```

Marking a function with `async` means that it will run asynchronously. This allows it to have `await` expressions in its function body. `await` expressions are one way to deal with an expression returning its value asynchronously.

In the example above, the function `getFileLinks()` is marked `async`.

`await` is used twice, once to await for the result from calling fetch on a backend server route, and again to await the retrieval of the JSON from that fetched result.

[`async` functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
and
[the `await` operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)
on MDN.


## Spread Operator `...`

The "spread" operator, `...`, is used to "expand" an iterable object into its elements in place.

The below example is borrowed
[from MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
and modified.

```jsx
// 
const numbers = [1, 2, 3];

// equivalent
console.log(sum(numbers[0], numbers[1], numbers[2]));

// equivalent
console.log(sum(...numbers));
```

[Spread operator on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)