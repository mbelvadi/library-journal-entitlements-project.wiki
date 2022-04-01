The first frontend tests have been committed to the repo; they can be found in [`client/src/tests`](https://github.com/UPEI-Android/library-journal-entitlements-project/tree/main/client/src/tests).

If wanting to create new tests, you can observe the style of testing in the files there.

# Notice - Use `userEvent` not `fireEvent` for testing user inputs

Going forward, we should not use [`fireEvent`](https://testing-library.com/docs/dom-testing-library/api-events/). We should use [`userEvent`](https://testing-library.com/docs/user-event/intro/) for all future testing and if we get the chance, quickly rewrite old ones.

## Know when to use `act()`

Inside a test, if you are changing the state of a React component, you **MUST** make the change to the state inside an `act()` function.

A use of `act()` may look like this:
```javascript
const component = screen.getByLabelText(/component-label/i);
const submitButton = screen.getByText(/submit/i);
const newValue = 10;

act(() => {
  fireEvent.change(component, { target: { value: newValue } });
});

act(() => {
  fireEvent.click(submitButton);
});
```

You provide `act()` with a function which performs the state change you wish to happen.

If you are trying to change the state of a component which depends on the completion of changing the state of another component (like in the example above), you must write another `act()` so that the state change will be visible to the application.


## Documentation for Test Libraries

This project uses Jest as the test suite runner and React Testing Library for React component and DOM testing.
You can find [the documentation for Jest here](https://jestjs.io/docs/using-matchers), [the documentation for Testing Library here](https://testing-library.com/docs/queries/about), and [the documentation for Jest-DOM here](https://github.com/testing-library/jest-dom#table-of-contents).
