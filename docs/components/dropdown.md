# Dropdown

Input to choose from given list of options

### Usage

#### Single string selection
```jsx
const App = () => {
    const [user, setUser] = useState(null);

    return (
        <Dropdown
            options={['Mark', 'Jessica', 'Gista']}
            value={user}
            onChange={item => setUser(user)}
        />
    )
}
```

#### Object selection
```jsx
const App = () => {
    const [user, setUser] = useState(null);

    return (
        <Dropdown
            options={[
                {id: 1, name: 'Riyan'},
                {id: 2, name: 'Satria'},
                {id: 3, name: 'Gista'},
                {id: 4, name: 'Vilaila'},
            ]}
            value={user}
            onChange={item => setUser(user)}
            objectKey={'name'}
        />
    )
}
```

For object selection, give a property name in `objectKey` prop. This used for displaying the value once selected and unique identifier

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|options|`array`|✅||List of options, can be a `string` or `object`
|value|`string`, `object`|✅|||
|objectKey|`string`|conditionally||A property name to display the value of selected item. Required if the `options` is `object`|
|style|`StyleSheet.Props`|||Override the input's style