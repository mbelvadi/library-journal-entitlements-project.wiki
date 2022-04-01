This is a simple resource to help you identify language features that are used in this project's codebase.

## MDN - The Best Reference

For general Javascript referencing, **there is no better resource than [MDN](https://developer.mozilla.org/en-US/).**

You can use the site to navigate the documentation, or append 'MDN' to your Google searches.

You will have to know roughly the name of the thing you're looking for. But, once you know the name, MDN will have all the answers you could ever want.

## Arrow Functions () => {}
```jsx
() => {}; // no name; "anonymous" function

// is roughly equivalent to:
function namedFunc(){}; // named therefore not anonymous, non-arrow function


const func = (var) => {
    console.log(var);
};

// is equivalent to:
const func = function(var) {
    console.log(var);
};


// don't use these; the function variables can be reassigned
let func = (var) => {
    console.log(var)
}

function func(var) {
    console.log(var)
};

func = (newVar) => { differentBehavior(); } // valid; now calling func will behave differently

```
This is Javascript shorthand for a function, known as "arrow functions".

In the first instance, we are creating an anonymous function that accepts nothing and executes nothing. You will often see anonymous functions used as parameters when calling other functions.

In the second, we are using the shorthand to define a function by using the characters `=>` instead of typing out "function".

In the third instance, we define a named function similarly to the second instance, however, the named function is just a function object and can be reassigned to be a different function. Most of the time this is not desired. More on `const` in [`const` vs `let` vs `var`](#const-vs-let-vs-var)

[Arrow Functions on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions). 

## JSX - "Why is there HTML in my Javascript?"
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

The function provided to `useEffect()` will run when the value of any of the variables passed in the dependencies array.
If no dependencies array is provided, the provided function will run every time the component is rendered.
If the array is empty, `[]`, the function will run once when the component is constructed.

[React docs on "Using the Effect Hook"](https://reactjs.org/docs/hooks-effect.html).

## Ternary Operator ? :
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
const myList = [ 0, 1, 2 ];
myList.push(3); // valid. the list will be mutated
myList = [ 4, 5, 6]; // invalid. reassignment of const variables is not allowed
```

`let` is equivalent to `const` except it allows reassignment.

`var` declarations make the variable of global scope. Global state is frowned upon, inconsistent, and should never *need* to be used.

We recommend you use `const` until you find out you need to reassign the variable. If you do have to reassign, please use `let` and never `var`.

## Destructuring { var1, var2 } = getObject();

```jsx
const { style, apiRoute } = React.useContext(AppContext);

// equivalent to : 
const result = React.useContext(AppContext);
const style = result.style;
const apiRoute = result.apiRoute;


// can also assign to differently named variables
const { style: myStyle, apiRoute: myApiRoute } = React.useContext(AppContext);

// equivalent to : 
const result = React.useContext(AppContext);
const myStyle = result.style;
const myApiRoute = result.apiRoute;
```
Destructuring is a shorthand for assigning the contents of an object to one or more local variables.



[Destructuring on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#object_destructuring)


## WIP - Snippets to describe/explain
```jsx
// useState()
const [fileLinks, setFileLinks] = React.useState([]);

// async and await
const getFileLinks = async () => {
    const data = await (await fetch(`${apiRoute}/list-files`)).json();
    setFileLinks(data);
  };

```



[React `useState()`](https://reactjs.org/docs/hooks-state.html)