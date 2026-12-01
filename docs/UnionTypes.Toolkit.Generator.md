# UnionTypes.Toolkit.Generator

A C# source generator package for generating custom union types compatible with the C# union types feature.

It currently implements a source generator that generates non-boxing unions with a variety of customization options to help you generate the best storage layout for your union's case types.

The generator is purely standalone; the generated union source does not depend on other libraries at runtime to function.

It may include additional generators in the future.

## Declaring a Non-Boxing Custom Union Type

Declare a partial struct type with `@union` in its leading comments and a partial constructor for each case type for the generator to implement.

The generator will layout the contents of the custom union so that the fields storing the different case types are overlapped with each other using the same memory space, if possible, or at least consume less space than simply having separate fields for each case type. By default, no case value is boxed.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(int value);
    public partial MyUnion(float value);
    public partial MyUnion(string value);
    public partial MyUnion(IManifest value);
    public partial MyUnion(Coordinate value);
    public partial MyUnion(Address value);
}

record struct Coordinate(float Longitude, float Latitude);
record struct Address(int Id, string Name);
interface IManifest { ... }
```

In this example, there will be a single field storing a struct that contains enough space to store either an int, float, Coordinate or the address ID and a separate object field used to store either a string, IManifest or the address name.

## Discriminated Unions

The C# union feature is not a traditional discriminated union but is instead a type union that allows you to use any types you choose as part of the union, and not just types that are declared together with the union.

You can simulate a discriminated union by declaring custom types for each case of your union. To avoid naming conflicts, you can to declare the cases as nested types within the union's body.

```csharp
// @union
public partial struct Delivery
{
    public partial MyUnion(Address value);
    public partial MyUnion(Employee value);
    public partial MyUnion(Unknown value);

    public record struct Shipping(string name, string street, string country, string region);
    public record struct Digital(string email);
    public record struct Unknown;
}

Delivery u = new Delivery.Digital("itsme@email.net");
```

If nested declared types are case types, you can omit the declaration of the partial constructors.
The generator will assume the nested types are intended to be case types.

```csharp
// @union
public partial struct Delivery
{
    public record struct Shipping(string name, string street, string country, string region);
    public record struct Digital(string email);
    public record struct Unknown;
}
```

To complete the illusion that the generated type union is a discriminated union, you can enable factories.  See below.

```csharp
// @union @factory
public partial struct Delivery
{
    public record struct Shipping(string name, string street, string country, string region);
    public record struct Digital(string email);
}

var u = Delivery.Digital("itsme@email.net");
```

## Factories

The generator can generate factory methods for your union, for all the simple constructable types used as case types. 

Using factories instead of using `new` to construct a case type will produce a union instance instead of a case type instance. This will allieviate the need for target typing to coerce the value into the union type and is more consise than constructing both the case value and union instance manually.

To do this, include the `@factory` property in the comments before the union.
The factory methods will be generated as extension methods in an extension class in the same namespace as the union type. This is done so the factory and any associated nested type can share the same name.

```csharp
// @union @factory
public partial struct Shape
{
    public record struct Point(float X, float Y);
    public record struct Circle(Point Center, float Radius);
    public record struct Rectangle(Point TopLeft, Point BottomRight);
    public record struct Unknown;
}

var shape = Shape.Point(10f, 20f);
if (shape is Shape.Point p) { ... }
```

**Singletons**  
While you will probably use structs for case types to avoid all boxing, if a case type itself has no members the generator will form a union containing the same  instance of that case type each time the factory is called to avoid unnecessary allocation.

```csharp
// @union @factory
public partial struct Door
{
    public record Open;
    public record Closed;
    public record Ajar(float Percent);
}

var state = Door.Closed(); // always the same instance
if (state is Door.Closed) { ... }
```


## Null Protection

If no case type allows for null (only known value types and non-nullable references as cases) the union will be generated to throw a `NullArgumentException` if somehow constructed with a null value.

If any case type is a type parameter that is not constrained to struct this protection will not be enabled since null may be a valid value given the constructed form of the generic union.

## Default Values

Because the union type is implemented as a struct it is possible to encounter unions that are not property initialized. 
This can happen when the union is a member of a class, an element of an array or if assigned the value `default`.
Any union not explicitly assigned a value is considered to be uninitialized.

When this happens the union will behave like it has the value  `null`. 
This can be surprising for unions that do not normally allow for null values, since the compiler will not require you to handle the null case in a switch expression.  

To avoid this you can choose to have the union return a different value when it is in its uninitialized state.

To do this, declare a default value in one of the case constructors.
This value will be used when the union in uninitialized.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(string value);
    public partial MyUnion(int value = 0);
}
```

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(string value = "default");
    public partial MyUnion(int value);
}
```

Alternatively, declare a static field or property named `DefaultValue`. This member does not need to be public. It will be referenced and returned as the value when the union is uninitialized.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(string value);
    public partial MyUnion(int value);
    private static readonly string DefaultValue = "default";
}
```

```csharp
// @union
public partial struct Pet
{
    public partial MyUnion(Cat value);
    public partial MyUnion(Dog value);
    private static Cat DefaultValue { get; } = new Cat("Felix");
}
```

Unions that allow null as a value cannot have a separately specified default value.
The default for a union that allows null will be null.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(string? value = "default"); // error: cannot specify default and have nullable case
    public partial MyUnion(int value);
}
```

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(string? value);
    public partial MyUnion(int value);
    private static readonly string DefaultValue = "default"; // error: cannot specify default and have nullable case
}
```

## Storage Layouts

A union is typically generated using a tagged layout.
It has one field that is the tag that determines which case the union currently contains and a variety of one or more other fields to store the possible values for each kind of case.
The source generator will pick the optimal storage layout for each case type based on an algorithm used to minimize the memory footprint of the struct.
It will attempt to overlap in memory types or parts of types from different cases that the runtime will allow to be overlapped and otherwise share fields if possible.

You can influence the source generator to pick an alternative layout for each case if so choose.
You may, for example, want cases with small struct values to overlap but large ones to box to avoid the memory footprint getting too large.

If all case types are reference types (or boxed structs via customization options below), the union will be generated using a layout that contains only a single field of type object with no tag field.

### Customizing The Layouts

You can override the layout algorithm per case by using annotations in the comments preceding each case type's constructor.

**@box** - store a boxed value-type in an object field.  
**@isolate** - use a separate strongly typed field.  
**@overlap** - put the case's field in a shared/overlap memory space with other cases.  
**@decompose** - break down the value into its members and store the overlappable and non-overlappable part separately.

For example, if a struct cannot be overlapped with other cases because it contains one or more reference type members, the struct will be decomposed into its members if possible, and those members will be stored, and then the value will be recomposed from those parts when accessed.

If you don't want this to happen, you can use the @isolate annotation to keep the value whole by using an extra field to store it, increasing the memory footprint of the union, or use the @box annotation to box it instead and store it in the same field used to store the string or IManifest cases.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(int value);
    public partial MyUnion(flaot value);
    public partial MyUnion(string value);
    public partial MyUnion(IManifest value);
    
    // @box
    public partial MyUnion(Coordinate value); // store this as a boxed object
    
    // @isolate
    public partial MyUnion(Address value); // use a separate field for this one
}

record struct Coordinate(float Longitude, float Latitude);
record struct Address(int Id, string Name);
interface IManifest { ... }
```

### @overlap

The source generator assumes the metadata found in external libraries to be accurate and will automatically choose to overlap a struct type if all fields are overlappable types.

Typically, specifying the `@overlap` annotation does nothing since the case would have already been chosen to be overlapped. However, you may want to add the annotation for clarity in the source code.

However, if you specify `@overlap` on a type known to not be overlappable, the generator will produce a warning and not overlap the type.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(int value);
    
    // @overlap
    public partial MyUnion(string value);   // warning! not overlappable, is a reference type

    // @overlap
    public partial MyUnion(GoodStruct value); // okay, was going to do this anyway

    // @overlap
    public partial MyUnion(BadStruct value); // // warning! not overlappable, contains references types
}

public record struct GoodStruct(int x, float y);
public record struct BadStruct(int X, string Y);
```

### @decompose

Like with overlapping, the source generator assumes the metadata found in the external libraries to be accurate.

The generator will choose to decompose a struct if it is not overlappable and if it determines that it can trust the shape of the type. Structs are trusted if the constructors have matching deconstructors and additional fields and properties are public and assignable in order to recompose the value when retrieved from the union. If it finds other non-public fields unrelated to assignable auto-properties it will not choose to decompose the type and instead store it as an isolated field.

If the generator does not choose to decompose your struct case, but you are confident it can be trusted you can specify the `@decompose` annotation to request it do so.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(GoodStructA value);  // automatically decomposed
    public partial MyUnion(GoodStructB value);  // automatically decomposed
    public partial MyUnion(GoodStructC value);  // automatically decomposed

    // @decompose
    public partial MyUnion(GoodStructD value);  // okay, but was already going to decompose

    // @decompose
    public partial MyUnion(BadStructE value); // okay, if you say so, but Z will be lost

    // @decompose
    public partial MyUnion(BadStructF value); // Warning! will not decompose
}

public record struct GoodStructA(int X, string Y);
public record struct GoodStructB(int X) { public string Y { get; init; } }
public record struct GoodStructC { public int X { get; init; } public string Y { get; init; } }
public struct GoodStructD { public int X; public string Y; }
public record struct BadStructE(int X) { public string Y; internal float Z; }
public struct BadStructF(int x) { private readonly int _x = x; public int X => _x; }
```

Some structs can still not be decomposed even if you request it. This may happen for reasons such as the generator's inability to determine how constructor parameters correspond to properties. If `BadStructF` had a matching deconstructor to its constructor or a default constructor and X was assignable, then it would have been allowed to decompose.

### @isolate

You can choose to have any case isolated into its own field. This happens automatically if the case cannot be overlapped or decomposed. If the generator would have chosen to overlap or decompose and you determine that neither is suitable or safe, you can specify the `@isolate` annotation to force it to be isolated in a separate field.

```csharp
// @union
public partial struct MyUnion
{
    public partial MyUnion(int value);

    // @isolate
    public partial MyUnion(float value); // okay, but unnecessary

    // @isolate
    public partial MyUnion(SketchyStruct value); // okay, good idea, this struct may contain references or inaccessible members

    // @isolate
    public partial MyUnion(string value); // ignored: will still use shared object field
}
```

This can be a good idea if you have reasons to believe that metadata may not be accurate and the type may contain either non-overlappable members or contain data you don't wish to lose from decomposition.

### @box

The source generator will never choose to box a struct value, but you can request it using the `@box` annotation.

```csharp
// @union
public partial struct MyUnion
{
    // @box
    public partial MyUnion(int value);      // okay

    // @box
    public partial MyUnion(string value);   // okay, was already going to store in object field anyway
}
```

*You can choose this an alternative to using @isolate when you believe the metadata for a case type is incomplete and should not be overlapped or decomposed.*
