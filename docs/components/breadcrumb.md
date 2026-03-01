# Breadcrumb

Display path to the current resource

### Usage
```jsx
<Breadcrumb
    items={[
        {text: 'Dashboard', onPress: item => console.log(item)},
        {text: 'Master'},
        {text: 'Produk'},
    ]}
    gap={15}
/>
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|items|`array`|✅||Full path with current resource at the last index|
|gap|`integer`|||Whitespace between each item (including icon separator)|
|icon|`<IconComponent />`|||Override the icon separator|

Use `@expo/vector-icons`, `@react-native-vector-icons/vector-icons`, `react-native-svg` for the icon component