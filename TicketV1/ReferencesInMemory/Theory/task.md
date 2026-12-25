## References

What about references, like `&String` or `&mut String`? How are they represented in memory?

Most references in Rust are represented, in memory, as a pointer to a memory location.\
It follows that their size is the same as the size of a pointer, a `usize`.

You can verify this using `std::mem::size_of`:

```rust
assert_eq!(std::mem::size_of::<&String>(), 8);
assert_eq!(std::mem::size_of::<&mut String>(), 8);
```

A `&String`, in particular, is a pointer to the memory location where the `String`'s metadata is stored.\
If you run this snippet:

```rust
let s = String::from("Hey");
let r = &s;
```

you'll get something like this in memory:

```
                     +--------------------------+
                     v                          |
      +------------- s -------------+      +----|----+
      |         |        |          |      |    |    |
Stack | pointer | length | capacity |      | pointer |
      |    |    |   3    |    3     |      |         |
      +----|----+--------+----------+      +---------+
           |                                    r
           v
       +---+---+---+
Heap   | H | e | y |
       +---+---+---+
```

Here, `r` points to the entire `String` value `s`. The pointer inside `s` points to the bytes on the heap.
The same goes for `&mut String`.

## Not all pointers point to the heap

The example above should clarify one thing: not all pointers point to the heap.\
They just point to a memory location, which _may_ be on the heap, but doesn't have to be.

> 💡 **Note**
>
> [Later in the course](../../../Traits/StringSlices/Theory/task.md) we'll talk about **fat pointers**,
> i.e. pointers with additional metadata. As the name implies, they are larger than
> the pointers we discussed in this chapter, also known as **thin pointers**.
