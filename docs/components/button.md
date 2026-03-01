# Button

Clickable area to trigger something

### Usage
```jsx
<Button onPress={() => console.log('Hello world')}>Click Me</Button>
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|children|`string`, `React.Children`|✅||||
|onPress|`function`||||
|onLongPress|`function`||||
|accent|`string`||`PRIMARY`|ENUM : `PRIMARY`, `SECONDARY`, `TERTIARY`|
|circle|`boolean`||`false`|Make the button become circle|
|full|`boolean`||`false`|Make the button to grow at it's maximum width|
|color|`string`||`COLORS.primary`|Color of the button (varies depend on `accent`)|
|size|`integer`||`36`|Button's height|
|style|`StyleSheet.Props`|||Override the button's style|