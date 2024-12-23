DOM Manipulation Using Refs and Forwarding Refs:
Refs in React are used to access DOM elements or React components directly. They are particularly helpful when you need to:
Focus on an input element.
Measure the size or position of elements.
Forwarding Refs allows a parent component to pass a ref through to a child component, enabling access to the child’s DOM element. This is useful for higher-order components or when working with reusable UI components.

Render Props and Higher-Order Components (HOCs)
Render Props:
A pattern for sharing logic between components by using a function as a child.
Allows dynamic rendering of UI by passing a function to a component.
Higher-Order Components (HOCs):
A function that takes a component and returns a new component by making some changes.
Useful for reusing component logic (e.g., authentication, data fetching).
In functional components, HOCs use hooks for state management and logic sharing.

Custom Hooks:
We use custom hooks for reusability.
Follow the "use" naming convention (e.g., useFetch, useAuth).
Protected Routes:
Protected routes ensure that only authenticated users can access specific pages. This is implemented by checking user authentication status and redirecting unauthenticated users to log in or error pages.

Fragments:
Fragments help us group multiple elements without adding an extra DOM node.
We need to use <React: fragment>  or shorthand <>.

Code Splitting:
Helps in breaking large bundles into smaller chunks, improving load times.
It is done using dynamic imports or React’s React.lazy and Suspense.
Lazy Loading:
Loads components only when they are required.
Reduces the initial bundle size and speeds up page rendering.

Using PureComponent Class:
It is a react class that automatically implements shouldComponentUpdate.
Avoids re-rendering when props and state have not changed.
Using React.memo:
React.memo is used in functional components to memorize rendered output.
It avoids unnecessary renders for unchanged props.

Environment Files:
Store environment-specific variables (e.g., API keys, URLs).
Use .env files and access variables via process.env.

Controlled Components:
Form elements value is controlled by React state.
Provide more control and validation capabilities.
Uncontrolled Components:
Form elements maintain their internal state without using React state.
We use refs to access the form’s current value.


Feature	        Local Storage	                Session Storage	                Cookies
Capacity	5-10 MB	                         5-10 MB	                 4 KB
Persistence	Until explicitly cleared	Until browser tab is closed	Expiry-based (set by developer)
HTTP Requests	Not sent with requests	        Not sent with requests	        Sent with every request
Use Case	Storing preferences	        Temporary data	                Authentication, tracking

REDUX TOOLKIT :
Reduced Complexity: Simplifies state management by providing utilities like configureStore and createSlice.
Boilerplate Reduction: Combines actions and reducers in a single, cohesive unit.
Improved Developer Experience: Built-in DevTools support and middleware for handling asynchronous logic.

configureStore :
A utility function for setting up the Redux store with minimal configuration.
Automatically integrates Redux DevTools and middleware like redux-thunk.
createSlice :
Simplifies creating reducers, actions, and action types.
Each "slice" represents a section of the application state.
