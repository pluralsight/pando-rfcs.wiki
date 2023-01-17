# Context
Currently, there are some HS API's that are designed to be combined with the use of React-utils hooks together. Depending on the API/use-case, the user experience can be overly cumbersome or visually exhaustive.

Example:
```javascript
 const rovingTabIndexProps = useRovingTabIndex()
  const submenuNavProps = useSubmenuInteraction()
  const submenuStyles = getMenuProps({
    label: props.label,
  })
  const listItem = getMenuItemProps()
  function onTriggerBlur(e) {
    submenuNavProps.trigger.onBlur(e)
    rovingTabIndexProps.onBlur(e)
  }
  return (
    <li {...listItem.menuListItem}>
      <button
+        {...listItem.menuItem}
+        {...submenuNavProps.trigger}
+        {...rovingTabIndexProps}
+        onBlur={onTriggerBlur}
      >
...
```

## Problem to solve
What can we do within the Pando internal tools (non-user facing) can we create to easily combine API's whether they are React-utils hooks _or_ HS helpers.

## Idea session (15 min)

_IDEA: How can can we make Pando libraries easier/faster to write without using components? We support the use of components, but initially, they might not always be the answer to all problems._

- Something _like_ class merging except using prop merging that's compatible for any Pando API (C)
- Return a fleshed out component in X framework (similar to the concept of what React does for JSX tags)? (C)
- Return something functional that applies properties rather than returns them (T)
- Allow API chaining (vanilla JS APIs, `.map().filter()`)? (C)
- Create a multi-language plugin that allows a new syntax that interprets multiple API's and creates the props[^1] (C)
- Higher Order helper that combines everything on the user-side (T)

[^1]: Each framework would use a unique prop that utilizes a plugin Pando provides that allows them to natively write a new prop/attr on a component that would list the API's like a class (or similar).

## Action Items
Return next week to either continue idea session or eliminate/accept current ideas.