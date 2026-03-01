# Dialog

An overlaid window / popup to display important

### Usage
```jsx
const App = () => {
    const [isVisible, setVisible] = useState(false);

    return (
        <>
            <ScrollView>
                <Button onPress={() => setVisible(!isVisible)}>Open Dialog</Button>
            </ScrollView>

            <Dialog visible={isVisible} setVisible={setVisible}>
                <Dialog.Title>Dialog Title</Dialog.Title>
                <Dialog.Body>
                    <Text>Hello world</Text>
                </Dialog.Body>
                <Dialog.Actions>
                    <Button onPress={() => setVisible(false)}>Close</Button>
                </Dialog.Actions>
            </Dialog>
        </>
    )
}
```