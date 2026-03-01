# Table

A table view, what else it could be?

### Usage
```jsx
const users = [
    {name: "Riyan", email: "riyan@gmail.com"},
    {name: "Satria", email: "satria@gmail.com"},
];

<Table>
    <Table.Row isHeader>
        <Table.Cell>Name</Table.Cell>
        <Table.Cell>Email</Table.Cell>
    </Table.Row>
    { users.map((usr, u) => (
        <Table.Row key={u}>
            <Table.Cell>{usr.name}</Table.Cell>
            <Table.Cell>{usr.email}</Table.Cell>
        </Table.Row>
    ))}
</Table>
```