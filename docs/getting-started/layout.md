---
sidebar_position: 2
---

# Layout

There are 2 ways of layouting method we can use :

## Inline

Basically this is a `<View />` component that has `flexDirection: 'row'` style. But we can adjust the align, gap, and justify just from the props

### Usage
```jsx
<Inline gap={10} alignItems="flex-start" justifyContent="center">
    <Text>Hello</Text>
    <Text>World</Text>
</Inline>
```

### Props
|prop|type|req?|default|
|---|---|---|---|
|gap|`integer`||`20`|
|alignItems|`string`||`center`|
|justifyContent|`string`||`flex-start`|

## Grid

Inspired by tailwindcss's grid system, we can divide the component into number of column we desired, evenly.

### Usage
```jsx
<Grid col={3}>
    <Text>Hello</Text>
    <Text>you</Text>
    <Text>all</Text>
</Grid>
```

### Props
|prop|type|req?|default|
|---|---|---|---|
|col|`integer`||`2`|
|gap|`integer`||`20`|

