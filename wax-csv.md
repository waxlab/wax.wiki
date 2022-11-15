

# wax.csv - CSV handling


###### wax.csv.open
- **`wax.csv.open(file, mode: string [, sep: string, quo: string]) : csvdata | ( nil, string )`**


Open a CSV file and returns its handler.

`mode` should be one of:
* `r` Open file to be read
* `w` Open file to be written

There are two optional parameters:
* `sep` indicates the separator to be used (default `,`)
* `quo` indicates the quoting character to be used (default `"`)

This function returns `csvdata` userdata on success, or `nil` and a message
on error. See `wax.csv.irecords()`, `wax.csv.records()` and
`wax.csv.write()` for examples.

###### wax.csv.irecords
- **`wax.csv.irecords( csvdata ) : iterator()`**
- **`csvdata:irecords() : iterator()`**


Return iterator function to retrieve csv records as Lua index/value tables
(tables indexed by number position of csv columns)


###### wax.csv.records
- **`wax.csv.records(csvdata [, head: list]) : iterator()`**
- **`csvdata:records([head: list]) : iterator()`**


Return an iterator function retrieve csv records as Lua key/value tables.

The first CSV record is used by default as field names when using this
function and so it is not retrieved by the iterator as a result record.

When the optional `head` list of strings is specified, then its values are used as
field names and the first CSV record is retrieved as result record like
any subsequent record.
When a value or header is not found to its counterpart then the value is
not added to the retrieved record table.

###### csvdata
- **`csvdata:write(values: list)`**


Writes a list into file respecting the separator. It not checks for the
amount of items on the list, so take care on nil values.

###### csvdata
- **`csvdata:close() : boolean`**


Try to close a not closed csvdata handler. It returns true on success or
false on an already closed handler