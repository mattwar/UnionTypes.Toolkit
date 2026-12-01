# UnionTypes.Toolkit

This library contains a collection of common union types compatible with the C# Union Types feature.

**Option**

The `Option<TValue>` union type allows you to represent either `Some<TValue>` or `None` without boxing.

**Result**

The `Result<TValue, TError>` union type allows you to represent either `Success<TValue>` or `Failure<TError>` without boxing.

**Union**

A family of generic union types `Union<T1, T2>`, `Union<T1, T2, T3>`, etc.

You can use these without declaring a unique named union type.
The held value will be boxed, however.

**FatUnion**

A family of generic union types `FatUnion<T1, T2>`, `FatUnion<T1, T2, T3>`, etc.  

You can use these without declaring a unique named union type.
The held value will not be boxed, but the type requires a memory footprint similar to using a tuple.