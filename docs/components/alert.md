# Alert

Shows a callout for user attention

### Usage
```jsx
<Alert
    title="Payment Sent"
    body="Your payment have been sent"
/>
```

### Props
|prop|type|req?|desc|
|---|---|---|---|
|title|`string`|✅||
|body|`string`|||
|icon|`<IconComponent />`|||
|iconSize|`integer`||size of icon's container|
|iconStyle|`StyleSheet.Props`||style object for icon's container|
|contentStyle|`StyleSheet.Props`||style object for title and body area|

Use `@expo/vector-icons`, `@react-native-vector-icons/vector-icons`, `react-native-svg` for the icon component