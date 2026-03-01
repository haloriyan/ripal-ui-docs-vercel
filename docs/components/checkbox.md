# Checkbox

State control to allow user to do something

### Usage
```jsx
const App = () => {
    const [isActive, setActive] = useState(false);

    return (
        <Inline>
            <Checkbox active={isActive} setActive={setActive} />

            {/* Use <Pressable /> for better experience instead of just raw text */}
            <Pressable onPress={() => setActive(!isActive)}>
                <Text>I agree to Terms and Condition</Text>
            </Pressable>
        </Inline>
    )
}
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|active|`React.state`|✅|||
|setActive|`React.state`|✅|||
|size|`integer`||20|Width & height of box's size in 1:1 ratio|
|icon|`<IconComponent />`|||Override icon component|
|color|`string`||`COLORS.primary`||