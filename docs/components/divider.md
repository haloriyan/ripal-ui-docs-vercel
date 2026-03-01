# Divider

A straightline to divide 2 different contents

### Usage

```jsx
<Divider label="End of Content" labelPosition="center" />
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|height|`integer`||`0.5`|Line's height / stroke width|
|label|`string`, `React.Children`|||Text label|
|labelPosition|`string`|||Enum : `left`, `center`, `right`|
|labelColor|`string`|||Label text's color|
|labelBackgroundColor|`string`|||Label's background color|
|labelStyle|`StyleSheet.Props`|||Override label's style|