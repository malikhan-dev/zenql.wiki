# Quick Tour

Lingo is a data querying framework designed to work with a wide variety of structures. Inspired by LINQ in C# and Streams in Java, it provides an expressive and flexible approach to processing data in Go.

### Simple!

<img width="1273" height="359" alt="Lingo5" src="https://github.com/user-attachments/assets/6b230dc5-01f7-47ad-b358-a1949f75c6b3" />

### Efficient!

Query and validate 50,000,000 records in under 5 seconds
<img width="1178" height="308" alt="Lingo6" src="https://github.com/user-attachments/assets/eed784b1-ecd0-4177-91a0-71108734ff15" />

### Rich Syntax!

<img width="1287" height="465" alt="Screenshot from 2026-05-06 21-03-58" src="https://github.com/user-attachments/assets/d6ebf9cb-6a20-4a91-bb2d-aa6e9f019e47" />

**Focus On The Problem You Want To Solve!**

_go get github.com/malikhan-dev/lingo@latest_

_go mod tidy_

**And Stay Tuned For More.**

# Types

This documents the core data and error types used by Lingo.

### `Queryable[T any]`

```go
type Queryable[T any] struct {
    Items []T
    Err   []OpError
}
```

Represents the main query result container.

- `Items []T` — the current result items
- `Err []OpError` — accumulated operation errors across the chain

Used by `From`, `Where`, `Filter`, `All`, `First`, `AllOrDefault`, and `FirstOrDefault`.

---

### `GroupedQueryable[K comparable, T any]`

```go
type GroupedQueryable[K comparable, T any] struct {
	Items map[K][]T
	Err   []OpError
}
```

Represents grouped query results (used by `GroupBy`).

- `Items map[K][]T` — grouped items by key
- `Err []OpError` — errors produced during grouping or previous steps

---

### `CollectStream[T any]`

```go
type CollectStream[T any] struct {
	Value T
	Err   OpError
}
```

Represents a single stream element returned from `CollectChan`.

- `Value T` — emitted data item
- `Err OpError` — emitted error item

`CollectChan` sends both data and errors through the same channel using this type.

---

### `OpError`

```go
type OpError struct {
	Code     int
	Err      error
	MetaData string
}
```

Standard Lingo operation error shape.

- `Code int` — numeric error code
- `Err error` — human-readable error message
- `MetaData string` — extra operation context (e.g. `"FirstOrDefault()"`, field name, etc.)

---

### `ErrFactory(code, metaData)`

```go
func ErrFactory(Code int, MetaData string) OpError {
	errStr := OpErrors[Code]

	return OpError{
		Code:     Code,
		Err:      errors.New(errStr),
		MetaData: MetaData,
	}
}
```

Creates a standardized `OpError` from a known code and metadata.

```go
err := ErrFactory(2, "FieldName")
```

### Error Codes (OpErrors)

| Code | Meaning                                        |
| ---- | ---------------------------------------------- |
| 1    | unable to fetch result based on given criteria |
| 2    | property does not exist on type                |
| 3    | unsupported type. a struct expected            |
| 4    | cant query on empty slice                      |
| 5    | index is out of range                          |
| 6    | specified type is not comparable               |

## Notes

- Lingo methods usually accumulate errors in []OpError rather than returning error directly.
- Collect() and related collectors expose both data and errors explicitly.

# From([]T) function

This Function Generates A Queryable[T] Type. Usually Used At The Begining Of A Chained Syntax To Start The Chains. It Accepts An Slice Of []T As Input And Returns A Pointer To A Queryable[T] Type.

# Where() Function

This Function Filters The Slices By A Specific Criteria. It Accepts fieldName and fieldValue as arguments. fieldName Is Of String Type. fieldValue Can Be Any Type. So Its The Users Responsibility To Pass The Correct Type. This Function Modifies The Queryable Type And Returns The Pointer For Any Further Operation.

<img width="466" height="42" alt="Screenshot from 2026-05-07 11-21-06" src="https://github.com/user-attachments/assets/573c4717-86ba-4bbf-b7d3-78872d3fa02c" />

**Important: The Field Value Must Be Exactly The Same Type As The Struct. For Example If Your Struct Has uinit32 Field, You Should Pass uint32(2) Not 2 **

<img width="377" height="40" alt="Screenshot from 2026-05-07 11-24-48" src="https://github.com/user-attachments/assets/224ac952-4f3f-4fda-a480-099c6e2ef3d9" />

# FirstOrDefault(), First()

This Two Functions Returns The First Item Of The Slice In A Chained Operation, Only Difference Is First() Panics When There Is No Item Collected Inside The Chain Operation, But FirstOrDefault() Simply Appends An Error (No items found). The Returning Type Is Still A Pointer To A Queryable[T] Type

# AllOrDefault(), All()

This Two Functions Returns All The Items Of The Slice In A Chained Operation, Only Difference Is All() Panics When There Is No Item Collected Inside The Chain Operation, But AllOrDefault() Simply Appends An Error (No items found). The Returning Type Is Still A Pointer To A Queryable[T] Type

# Collectors

**Introducing Collectors Since Version 1.3.2**

After A Chained Operation Like Where(etc).AllOrDefault(), If We Want To Have The Result And Unwrap Queryable To A Tuple Of []T, and []err... We Use Collect And CollectRange functions. Its Important To Know That After Calling Collect The Result Is Not A Pointer Anymore.CollectRange() Works Like Collect() But It Returns A Specific Number Of Items Supplied By 'cnt' argument.

<img width="705" height="38" alt="Screenshot from 2026-05-07 11-50-30" src="https://github.com/user-attachments/assets/bcb085a7-634d-43bd-8b78-41358fd37b6e" />

# Nested Search Example

Imagine We Have A Slice Of Users. Each User Has Multiple Addresses. We Want To Find All Users That In Their Addresses A Specific City Can Be Found. How Can Lingo Help Us?

<img width="1357" height="480" alt="Lingo8" src="https://github.com/user-attachments/assets/5d24d6c4-b998-4d62-b09a-6a945d138b8c" />

By Reading This Section You Might Have Some Idea What Any Function Actually Does!

# Any()

Any Function Accepts An Slice, And A Function That Returns A Boolean Depends On Specific Criteria. Any Function Itself Returns A Boolean Too.

<img width="694" height="81" alt="Screenshot from 2026-05-07 12-00-16" src="https://github.com/user-attachments/assets/182516c6-dc0e-4a45-bc3d-c3d38058c4b2" />
