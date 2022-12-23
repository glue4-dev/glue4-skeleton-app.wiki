# Glue4 Docs

<img src="https://user-images.githubusercontent.com/10435378/209341063-c3f968c1-4b48-412b-88c0-c52047a5751a.png" data-canonical-src="https://user-images.githubusercontent.com/10435378/209341063-c3f968c1-4b48-412b-88c0-c52047a5751a.png" width="128" height="128" />

## Introduction

We love building full-stack applications, but setting up state persistence to the backend, user authentication and data access permissions is always a hassle that takes away valuable feature development time. 

With Glue4, we provide an out-of-the-box solution that you can hook up with your frontend state management framework that will automatically take care of persisting and fetching your users’ state, as well as providing authentication and authorization.

Glue4 allows you to develop your application as if it were a purely offline application where all state is available locally and in-memory.

## Code Example

This is an example of how to use Glue4 as a Redux replacement. Usually the code would be split into several files, joined here for simplicity reasons: 

```tsx
// Using Glue4
import { configureStore, createSyncSlice, Provider } from "@glue4/redux/dist";
import { PayloadAction } from "@reduxjs/toolkit";
import { ExampleCounter } from "./components/Counter/ExampleCounter";

const initialState: number = 0;

const counterSlice = createSyncSlice({
  name: "counter",
  initialState,
  reducers: {
    reset: (_count) => {
      return 0;
    },
    increment: (count, { payload }: PayloadAction<number>) => {
      return count + payload;
    },
  },
});

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer,
  },
});

export const AppGlue4 = () => {
  return (
    <Provider store={store}>
      <ExampleCounter />
    </Provider>
  );
};

```

## Docs Structure

### [[1.) How it works]]

Start here if you want to understand the core concepts and philosophy behind Glue4.

### [[2.) Getting Started]]

This will walk you through getting setup with Glue4 in a matter of minutes. 

### [[3.) Component API Reference]]

Get an in-depth explanation of how each of the Glue4 components work and how to configure them.

### [[4.) FAQ]]

Glue4 is still in the very early beta, there is a lot functionality that still needs to be implemented and use cases that aren't completely specced out. Take a look at our FAQ for common concerns and security related insights. 

### [[5.) Roadmap]]

This is just the beginning, there are exciting times ahead! Have a look at our roadmap to see what you can expect from Glue4 in the future! 