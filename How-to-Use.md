# Operations

This program utilizes String inputs to get the solutions. 

## Inserting
### Commands
```
-i, --insert
```
### Key
Any integer positive number

### Structure
```
<COMMAND> [key]
```
### Return
Returns ```0``` if hash table is full

## Deleting
### Commands
```
-d, --delete
```
### Key
Any integer positive number

### Structure
```
<COMMAND> [key]
```
### Return
Returns ```0``` if key not found

## Searching
### Commands
```
-s, --search
```
### Key
Any integer positive number

### Structure
```
<COMMAND> [key]
```
### Return
Returns the index of the searched key  
Returns ```Not found``` if key not found

## Hash
### Commands
```
-h, --hash
```
### Structure
```
<COMMAND>
```
### Return
Returns the structure of the function being used to map in the hash table

# Usages

## Creating tables:
The first thing asked by the program is the size of the hash table, and has some stricted rules:

- Integer
- Greater than 1

### Example
```
Table size: 12

╒═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤══════╤══════╕
│ 0   │ 1   │ 2   │ 3   │ 4   │ 5   │ 6   │ 7   │ 8   │ 9   │ 10   │ 11   │
╞═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪══════╪══════╡
│     │     │     │     │     │     │     │     │     │     │      │      │
╘═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧══════╧══════╛
```

According to the table size, the rule of the hash function changes.

If the table size is a prime number, then the rule is set to be the mod of the table size:
```
h(x) = x mod TABLE.size
```

If the table size is not a prime number, then rule is set to be the mod of the previous table size prime number:
```
h(x) = x mod previous_prime(TABLE.size)
```

## Inserting

### Example
```
OPERATION: -i 12
```
or
```
OPERATION: --insert 12
```
#### Result
╒═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤══════╤══════╕
│ 0   │ 1   │ 2   │ 3   │ 4   │ 5   │ 6   │ 7   │ 8   │ 9   │ 10   │ 11   │
╞═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪══════╪══════╡
│  12 │     │     │     │     │     │     │     │     │     │      │      │
╘═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧══════╧══════╛

- If the table is full, it will return an error 

## Search

### Example
```
OPERATION: -s 12
```
or
```
OPERATION: --search 12
```
#### Result
╒═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤══════╤══════╕
│ 0   │ 1   │ 2   │ 3   │ 4   │ 5   │ 6   │ 7   │ 8   │ 9   │ 10   │ 11   │
╞═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪══════╪══════╡
│  12 │     │     │     │     │     │     │     │     │     │      │      │
╘═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧══════╧══════╛

- If the key is not found, it will return an error

## Deleting 

### Example
```
OPERATION: -d 12
```
or
```
OPERATION: --delete 12
```
#### Result
╒═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤═════╤══════╤══════╕
│ 0   │ 1   │ 2   │ 3   │ 4   │ 5   │ 6   │ 7   │ 8   │ 9   │ 10   │ 11   │
╞═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪═════╪══════╪══════╡
│     │     │     │     │     │     │     │     │     │     │      │      │
╘═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧═════╧══════╧══════╛

- If the key is not found, it will return an error
- After deleting, reinserts the keys to fix the keys indexes

## Deleting 

### Example
```
OPERATION: -h
```
or
```
OPERATION: --hash
```
#### Result

```
h(x) = x mod 11
```
