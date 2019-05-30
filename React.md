<img src="https://cdn.worldvectorlogo.com/logos/react.svg" width=400>

Guide and best practices for using the [React](https://reactjs.org/) framework.

## Style Guide

**Imports should use " " double quotation marks**

`import React, { Component } from "react";`

## Best Practices

**Always use [Typescript](https://www.typescriptlang.org/) to define Interfaces for a Class**

```
interface Props {
  foo: Bar;
}

interface State {
  foo: Bar;
}

class FooBar extends React.Component<Props, State>{}
```