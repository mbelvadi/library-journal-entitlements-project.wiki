The frontend tests can be found in [`client/src/tests`](https://github.com/UPEI-Android/library-journal-entitlements-project/tree/main/client/src/tests).

If wanting to create new tests, you can observe the style of testing in the files there. Here are [examples of tests written using React Testing Library](https://testing-library.com/docs/example-codesandbox).

# Notice - Use `userEvent` not `fireEvent` for testing user inputs

Moving forward, we should not use [`fireEvent`](https://testing-library.com/docs/dom-testing-library/api-events/). We should use [`userEvent`](https://testing-library.com/docs/user-event/intro/) for all future testing and if we get the chance, quickly rewrite old ones.

## Know when to use `act()`

Inside a test, before making assertions on a React component, sometimes you will need to use `act()` so that the component will be better "synced" with how it would behave in a normal browser environment.

Most of the time, React Testing Library provides functions that handle this. Please read [this excellent post about when to use `act()` and fixing `act()` warnings](https://kentcdodds.com/blog/fix-the-not-wrapped-in-act-warning).

You provide `act()` with a function which performs the state change you wish to happen.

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

If you are trying to change the state of a component which depends on the completion of changing the state of another component (like in the example above), you may need to wrap it in an `act()` so that the state change will be visible to the application.

You should only have to worry about this if state updates aren't occuring as expected in your assertions, or you get a warning in the console that something was updated outside of an `act()`.


## Documentation for Test Libraries

This project uses Jest as the test suite runner and React Testing Library for React component and DOM testing.
You can find [the documentation for Jest here](https://jestjs.io/docs/using-matchers), [the documentation for Testing Library here](https://testing-library.com/docs/queries/about), and [the documentation for Jest-DOM here](https://github.com/testing-library/jest-dom#table-of-contents).
