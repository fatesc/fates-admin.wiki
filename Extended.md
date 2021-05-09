# Extended Libs/Functions
## **string**

## startsWith
```lua
startsWith(str: string, searchString: string, rawPos?: number): boolean
```

Returns true if the sequence of elements of searchString converted to a String is the same as the corresponding elements of this object (converted to a String) starting at position. Otherwise returns false.

### Usage
```lua
local str = "1 3 4 2"
print(string.startsWith(str, "1")); -- true
print(string.startsWith(str, "3")); -- false
print(string.startsWith(str, "3", 3)); -- true
```
***
## trim
```lua
trim(str: string): string
```
Removes whitespace from both ends of a string. Whitespace in this context is all the whitespace characters (space, tab, no-break space, etc.) and all the line terminator characters (LF, CR, etc.).

### Usage
```lua
local str = "     test    "
print(string.trim(str)); -- "test"
```
***

## **table**

## tbl_concat
```lua
tbl_concat(...tbl: table): table
```
Merge two or more tables. This method does not change the existing tables, but instead returns a new table

### Usage
```lua
local table1 = {"a", "b", "c"}
local table2 = {"d", "e", "f"}
local merged = table.tbl_concat(table1, table2);
print(table.concat(merged, " ")); -- "a b c d e f"
```
***
## indexOf
```lua
table.indexOf(tbl: table, val: any): any
```
Returns the first index at which a given element can be found in the table.

### Usage
```lua
local table1 = {
    ["a"] = "value 1",
    ["b"] = "value 2",
    ["c"] = "value 3",
}
print(table.indexOf(table1, "value 2")); -- "b"
```
***
## forEach
```lua
forEach(tbl: table, ret: func): void
```
***
## filter
```lua
filter(tbl: table, ret: func): table
```
Creates a new table with all elements that pass the test implemented by the provided function.

### Usage
```lua
local table1 = {1, 2, 3, 4, 5, 6}
local evenNumbers = table.filter(table1, function(index, value)
    return value % 2 == 0
end);
print(table.concat(evenNumbers, " ")); -- "2 4 6"
```
***
## map
```lua
map(tbl: table, ret: func): table
```
Creates a new table populated with the results of calling a provided function on every element in the calling table.

### Usage
```lua
local table1 = {1, 2, 3, 4}
local map1 = table.map(table1, function(index, value)
    return value + 10
end);
print(table.concat(map1, " ")); -- "11 12 13 14"
```
***
## deepsearch
```lua
deepsearch(tbl: table, ret: func): void
```
goes through all of the elements through the table and calls a function on it
***
## flat
```lua
flat(tbl: table): table
```
Creates a new table with all sub-table elements concatenated into it recursively.
### Usage
```lua
local table1 = {
    ["a"] = {
        ["b"] = {
            ["c"] = "a"
        }
    }
}
local flat1 = table.filter(table1);
print(flat1[1]); -- "a"
```
***
## flatMap
```lua
flatMap(tbl: table, ret: func): table
```
Returns a new table formed by applying a given callback function to each element of the table, and then flattening the result. It is identical to a map() followed by a flat(), but slightly more efficient than calling those two methods separately
***
## shift
```lua
shift(tbl: table): any
```
Removes the first element from an table and returns the new table.
### Usage
```lua
local table1 = {
    1, 2, 3, 4
}
local shift1 = table.shift(table1);
print(table.concat(shift1, " ")); -- "2 3 4"
```
***
## keys
```lua
keys(tbl: table): table
```
Returns a table of a given object's own enumerable property names, iterated in the same order that a normal loop would
### Usage
```lua
local table1 = {
    ["a"] = 1,
    ["b"] = 2,
    ["c"] = 3
}
local keys1 = table.keys(table1);
print(table.concat(keys1, " ")); -- "a b c"
```