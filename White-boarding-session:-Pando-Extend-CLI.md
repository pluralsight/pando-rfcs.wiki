> "a well-designed system makes it easy to do the right things and annoying (but not impossible) to do the wrong things."

## Context

Component libraries historically have an problem revolving around flexibility/scalability - no matter the team (MUI, Chakra, etc.) there is eventually a need to re-write/build. How can we build a tool that utilizes the flexibility of Headless-styles to compliment a React components package to allow users to "extend" when they need more flexibility (vs. bloating components internally with extra logic eventually leading to a rebuild)?

Example:
```text
npx pando-extend Button
```

Would result in:

- Downloading the Button source code from the `pando` repo
- Adding all required dependencies to the users `package.json` file
- Writing a `pando-extended-components` directory
- Writing a `Button.tsx` file of the source code under the directory above

```text
 ExampleApp
  ├── App
  ├── components
+ ├── pando-extended-components
+ │   └──  Button.tsx
  ├── routes
  ├── tests
```

## Problem to solve
How can we provide a components library that has long term better scaling and maintainability than the common React component library?