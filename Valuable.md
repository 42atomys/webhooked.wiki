Valuable represent value who it is possible to retrieve the data in multiple ways.

From a simple value without nesting, or from a deep data source.

# Unprocessed types 
Unprocessed field never be processed or parsed by webhooked. Comma separated list don't work on unprocessed fields for example.

Can be useful if your value contains comma 

## Root plain text
```yaml
password: '123'
```
## Nested value
```yaml
password:
  value: '123'
```
## Nested multiples values
```yaml
password:
  values: ['123', 'abc']
```

# Processed types 
`valueFrom` will always have process on it.

## Static multiples values
This string field is a comma separated list.
```yaml
password:
  valueFrom:
    staticRef: "123,456"
```
## Environment variables
Extract value of the given environment variable name. Can be a comma separated list.
```yaml
password:
  valueFrom:
    envRef: ENV_VARIABLE
```