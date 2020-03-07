Redux Store
Ultimately, the “store” is where your application state is, well, stored. The store’s job is to identify the various reducers and middleware that need to be made available and used globally.

React uses “reducers” to hold and manage state. Reducers typically manage just one part of the larger application state. For example, in a storefront application, you would likely have a separate reducer for Products, Categories, and Carts

Here’s a sample reducer for a shopping cart. As you can see it creates an initial “empty” state, and then identifies what todo when a certain action (e.g. INITIALIZE) is called. Reducers always “Hear” that an action was dispatched, and use whatever “payload” they receive to do their work.