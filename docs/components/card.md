# Card

A box area to wrap any specific component, e.g : Blog post, notes, items

### Usage
```jsx
<Card>
    <Text>Card Content goes here</Text>
</Card>
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|children|`React.Children`|✅||||
|image|`string`||`null`|URI of image for the card's background|
|radius|`integer||`15`|Card's border radius|
|style|`StyleSheet.Props`|||Override card's style|
|imageStyle|`StyleSheet.Props`|||Override backgound image's style|