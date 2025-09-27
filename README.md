1. What is JSX, and why is it used?
JSX stands for JavaScript XML.
 It's a syntax extension that allows you to write HTML-like code directly within your JavaScript files.
 It makes the code cleaner and easier to read by visually showing the UI structure (the HTML part) right next to the logic that handles it (the JavaScript part).

2. What is the difference between State and Props?
Both State and Props hold data, but they serve different purposes:
Props (Properties): Think of Props as arguments or gifts passed from a parent component to a child component. They are immutable—the child component cannot change the data it receives. Props are used to transfer data down the component tree.
State: State is the data that a component manages internally. It is mutable (can be changed) using the useState Hook. State is used to track changes over time, like what's typed in an input or whether a button is clicked, and update the UI accordingly.

3. What is the useState hook, and how does it work?
The useState Hook is React's tool that allows functional components to have and manage state (dynamic data).
When you call useState(), it returns an array with two items:

The current state value (the actual data).

A setter function (e.g., setCount) used to update that value.

When you call the setter function, it tells React to save the new value and re-render the component, updating the UI.

4. How can you share state between components in React?
The primary method for sharing state between two components (especially siblings) is called "Lifting State Up."
 You move the shared state from the individual components up to their closest common parent component.
Data Flow: The parent component manages the state and then passes:
The data value itself to the components that need to display it (via Props).
The setter function to the components that need to change the data (via Props).

5. How is event handling done in React?
Event handling in React is the mechanism for responding to user interactions like clicks or input changes.

Syntax: Event attributes are written in camelCase (e.g., onClick instead of onclick).

Mechanism: You pass a JavaScript function reference directly to the event handler in the JSX, like this: <button onClick={handleClick}>. You do not call the function (i.e., you omit the parentheses ()).

Functionality: When the event occurs, the associated function is executed. React uses a SyntheticEvent system to ensure events behave consistently across different browsers.
