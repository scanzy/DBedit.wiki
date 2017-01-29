Avaliable types:

- [string](#string)
- [text](#text)
- [int](#int)
- [bool](#bool)
- [date](#date)
- [select](#select)

#String
Short text (single line), recommended for names, addresses, alphanumeric codes.

###`<length>`
You must specify maximum string length (max number or characters in string), we recommend using the same value set in corresponding database column.

Example: `<length>40</length>`

#Text
Long multiline text, recommended for descriptions, notes

###`<length>`
See [String](#string)

#Int
Integer number, recommended for ages, years, ids

#Bool
Boolean value (true or false), recommended for status flags (payed/not payed)

#Date
Date value, with day, month and year (4 digits)

#Select
Selectable value from a pre-defined set, recommended for categories (Manager, Director, Customer)