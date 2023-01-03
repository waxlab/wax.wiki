

# wax.csv

CSV handlers. Writes Lua tables to CSV and reads CSV through
iterators.

###### wax.csv.open
- **`wax.csv.open(file, mode:string [,sep, quo:string]) : CsvData | (nil, string)`**


Open a CSV file and returns its handler.

`mode` should be one of:
* `r` Open file to be read
* `w` Open file to be written

There are two optional parameters:
* `sep` indicates the separator to be used (default `,`)
* `quo` indicates the quoting character to be used (default `"`)

This function returns `csvdata` userdata on success, or `nil` and a message
on error. See `wax.csv.lists()`, `wax.csv.records()` and
`wax.csv.write()` for examples.

###### wax.csv.lists
- **`wax.csv.lists( csvdata ) : iterator()`**
- **`csvdata:lists() : iterator()`**


Return an iterator that retrieves each csv line as a list of values.

It provides a flexible way to get values when CSV has different number of
values in each line.

```lua
    local csv = require 'wax.csv'
    local csvh = csv.open(file,'r')
    local res = {}
    for list in csvh:lists() do
      assert(#list > 0)
      res[#res+1] = list
    end
```
