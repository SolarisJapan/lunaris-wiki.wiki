<img src="https://cdn.worldvectorlogo.com/logos/react.svg" width=400>

# Guide and best practices for using the [React](https://reactjs.org/) framework.

## Style Guide

**Make sure to have a Code formatter installed for your code editor.**

VScode users can use [Prettier - Code formatter](https://github.com/prettier/prettier-vscode) and set the settings to auto format on save and paste

```
"editor.formatOnPaste": true,
"editor.formatOnSave": true,
```

**Imports should use " " double quotation marks**

`import React, { Component } from "react";`

**Class Names should be lowercased and use hyphens for spaces**

`className="foo-bar"`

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