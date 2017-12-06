# PreFormat Column Value

For information on the annotation **tag:isrd.isi.edu,2016:column-display** specifics you can refer this [document](https://github.com/informatics-isi-edu/ermrest/blob/master/user-doc/annotation.md#2016-column-display)

The annotation is represented as follows: 

```javascript
{
   "CONTEXT_NAME" : {
       "pre_format": {
           "format": "%t",
           "bool_true_value": "YES",
           "bool_false_value": "NOPE",
       },
       ...
   }
}
```
The `pre_format` parameter of the annotation accepts an object with 3 properties. `format` is the actual formatting string which is passed the column value and is mandatory. It uses POSIX standard to format strings. 
The other 2 properties help to swap values of boolean true and false with relevant strings.

## Syntax

The format string uses following syntax:
```
%[flags][width][.precision]type
```

The placeholders in the format string are marked by `%` and are followed by one or more of these elements, in this order:

### Flags field: 

The Flags field can be zero or more (in any order) of:
```
   - (minus) Left-align the output of this placeholder. (The default is to right-align the output.). 
             This is used in conjunction with width field.

   + (plus)  Prepends a plus for positive signed-numeric types. positive = +, negative = -
             (The default doesn't prepend anything in front of positive numbers.)

   0 (zero)  When the 'width' option is specified, prepends zeros for numeric types. (The default prepends spaces.)
             For example, printf("%2X",3) produces  3, while printf("%02X",3) produces in 03.

   ' (quote) It separates numeric types by thousands using a comman(,) or other characters accroding to localization 

   #{char}   An optional padding specifier that says what character to use for padding (if specified). 
             Possible values are any other character precedeed by a # (hash). print("%#_5d",10) produces ___10
```

### Width field 
```
The Width field specifies a minimum number of characters to output, and is typically used to pad fixed-width fields, 
where the fields would otherwise be smaller, although it does not cause truncation of oversized fields.

For example, printf("%*d", 5, 10) will result in "   10" being printed, with a total width of 5 characters.
Though not part of the width field, a leading zero is interpreted as the zero-padding flag mentioned above, 
and a negative value is treated as the positive value in conjunction with the left-alignment flag mentioned above.

When used with the j (JSON) type specifier, the padding length specifies the tab size used for indentation.
```

### Precision Field

```
The Precision field usually specifies a maximum limit on the output, depending on the particular formatting type.

For floating point numeric types, it specifies the number of digits to the right of the decimal point that the 
output should be rounded.

For the string type, it limits the number of characters that should be output, after which the string is truncated.

For example, printf("%.3s", 3.42134) will result in 3.421 being printed.
```
         
### Type Field

It can be any of:

```
% — yields a literal % character
b — yields an integer as a binary number
c — yields an integer as the character with that ASCII value
d or i — yields an integer as a signed decimal number
e — yields a float using scientific notation
u — yields an integer as an unsigned decimal number
f — yields a float as is; see notes on precision above
o — yields an integer as an octal number
s — yields a string as is
t — yields true or false
X — yields an integer as a hexadecimal number (upper-case)
j — yields a JavaScript object or array as a JSON encoded string
```

### Named arguments:

Format strings may contain replacement fields rather than positional placeholders. Instead of referring to a certain argument, you can now refer to a certain key within an object. Replacement fields are surrounded by rounded parentheses - `(` and `)` - and begin with a keyword that refers to a key:

```js
value => { name: 'Dolly' }

format =>'Hello %(name)s'

Output => Hello Dolly
```

Keywords in replacement fields can be optionally followed by any number of keywords or indexes:

```js
value => [
    {name: 'Dolly'},
    {name: 'Molly'},
    {name: 'Polly'},
]

format => 'Hello %(users[0].name)s, %(users[1].name)s and %(users[2].name)s'

output => 
```
