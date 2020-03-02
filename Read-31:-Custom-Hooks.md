Custome Hooks

What are custom hooks?

When you use two or more basic hooks together, you are creating something called as a custom hook!


Extract duplicated logic from components
Share common functionality
But not state…
Take advantage of useEffect lifecycle
Common use cases – make things DRY!
Handle forms easily
Pre-fetch API data
Connect to services (like socket.io, Q, etc)

Example:
Hooks are exported as a function, named as useXXX()
Hooks return data or behaviors (functions) that are required to reuse their internal functionality
Hooks are imported into components
Components can re-use the hook functionality or data/state as needed
Hooks do not render


