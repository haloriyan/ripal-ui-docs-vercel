# Progress Bar

Display how long the process have been running

### Usage
```jsx
<ProgressBar
    value={30}
    label="Loading progress"
/>
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|value|`integer`|✅||Can be literal value or percentage, depend on given `from`
|from|`integer`||`null`|When not `null`, `value` become literal.|
|height|`integer`||24|||
|color|`string`||`COLORS.primary`|Hex color for the bar and its background|
|label|`string`, `React.Component`||`null`||
|labelPosition|`string`||`null`|Enum : `left`, `right`|
|radius|`integer`|||Override borderRadius for the bar|
