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

**Folder structure**

* Folder names should be lower case

`foo`

* File names should be CamelCased

`FooBar.tsx`

A component folder should have an Index file and an Index CSS/SCSS file as its point of entry.

```
component
|_foo
  |_Index.tsx
  |_Index.scss
```

This will make importing the Component referencing only its name and not having to include further sub directory clauses.

```
import Foo from "./foo";

#instead of
import Foo from "./foo/main.tsx";
```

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