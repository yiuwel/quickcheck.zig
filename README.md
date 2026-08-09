This is an implementation of the proptery-based testing for zig.
It is loosely a port of BurntSushi's [quickcheck](https://github.com/BurntSushi/quickcheck) for Rust, but it adopts a mutation-first approach to reduce its memory footprint.

```zig
const QCGen = @import("quickcheck");

func 

test "hello" {
    // replace null -> u32 seed `QCGen.init(1024)`
    try QCGen.init(null).quickcheck(.{}, struct {
        //pub fn reverse_is_involutory(a: []u8) QCGen.TestResult {
        //    const allocator = std.testing.allocator;
        //    const cpy = allocator.dupe(u8, a) catch @panic("OOM");
        //    defer allocator.free(cpy);
        //    std.mem.reverse(u8, cpy);
        //    std.mem.reverse(u8, cpy);
        //    return .from_bool(a.len >= 0);
        //}
        pub fn is_even(a: u15) QCGen.TestResult {
            const b = @as(u16, a) * 2;
            return .from_bool(b % 2 == 0);
        }
    });
}
```

There is still more work to be done to cover the basic types and to basic usability is correct.
But the difficult implementation details have been worked out.
I will build this out as I use it my projects.

It is possible to implement your own arbitrary() and shrink().
