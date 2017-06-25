# Description
The `Text` element renders the value specified by the `Content` attribute as plain text.

## Attributes

| Name        | Type           | Description  |
| ----------- |--------------- |:-------------|
|Content|Expression|The value to be rendered as content text.|

## Inherits from
[net:SimpleFrameworkType](/net:SimpleFrameworkType)

# Examples
## Using a literal string
```xml
<p>
   <net:Text Content="Foo" />
</p>
```
will be rendered as
```html
<p>
   Foo
</p>
```

## Using an expression
```xml
<p>
   <net:Text Content="$'Bar'.ToUpper()$" />
</p>
```
will be rendered as
```html
<p>
   BAR
</p>
```
