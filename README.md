# derive

Pure-Lin zero-dependency `std.gen` source generator for `@Debug`, `@Clone`, `@Builder`, and `@DeriveEq` (`@Equals`) struct and enum derivations in the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **`@Debug` (`DebugString(self) -> String`)**: deterministic debug formatting for structs (`User{ id: 42, name: "alice", secret: "***" }`) and enums (`Status.Active`, `Result.Code(200)`), supporting `I8..I64`, `ISize`, `U8..U64`, `USize`, `F32`, `F64`, `Bool`, `Char`, `String` (properly escaped), `?T`, `List[T]`, `Slice[T]`, `Array[T, N]`, key-sorted `Map[K, V]`, `Result[T, E]`, tuples, and nested derived types — plus field-level `@DebugSkip` and `@DebugMask` (`"***"` or custom mask).
- **`@Clone` (`Clone(self) -> <Type>`)**: deep value and heap container cloning (`String.Clone()`, `List[T]`, `Map[K, V]`, `?T`, `Result[T, E]`, `Array[T, N]`, tuples, and nested structs/enums).
- **`@Builder` (`<Type>Builder`)**: generates `pub struct <Type>Builder`, `<Type>.Builder()`, `New()`, fluent `With<PascalField>(self, val)`, mutable `Set<PascalField>(var self, val)`, `@BuilderDefault(expr)` field defaults, automatic `.None` defaults for `?T` fields, and `Build(self) -> <Type> ! String` required-field validation.
- **`@DeriveEq` / `@Equals` (`Equals(self, other: <Type>) -> Bool` + `Eq`)**: deep structural equality across scalars, `?T`, `List[T]`, `Map[K, V]`, structs, and enums, plus automatic `def <Type>: Eq` (`==` / `!=`) integration.
- **Clean `std.gen` diagnostics & pure in-memory engine**: reports source-mapped `std.gen.GenDiagnostic` errors when `@Builder` is placed on an `enum` or unsupported construct, and exposes `GenerateFromSnapshot`, `GenerateFromJson`, `GenerateOutput`, and `RunCli`.

## Installation & Generator Setup

Add `lin-community/derive` to `[dependencies]` and register a `phase = "sem"` generator entry in `lin.toml`:

```toml
[package]
name = "my_app"
version = "0.1.0"
entry = "src"

[dependencies]
"lin-community/derive" = "0.1.0"

[[generators]]
name = "derive"
phase = "sem"
entry = "derive_gen.lin"
```

Create `derive_gen.lin` at your project root:

```lin
import derive

pub fun Main() -> I64 {
	derive.RunCli()
}
```

Fetch dependencies:

```bash
lin fetch
```

## Supported Attributes

| Attribute | Targets | Generated API / Behavior |
| --- | --- | --- |
| `@Debug` | `struct`, `enum` | `pub fun DebugString(self) -> String` |
| `@DebugSkip` | `field` | Excludes the field from `DebugString()` output |
| `@DebugMask` / `@DebugMask("...")` | `field` | Masks sensitive values as `"***"` (or custom mask string) in `DebugString()` |
| `@Clone` | `struct`, `enum` | `pub fun Clone(self) -> <Type>` (deep-clones strings, lists, maps, options, nested types) |
| `@Builder` | `struct` | `pub struct <Type>Builder`, `<Type>.Builder()`, `New()`, `With<Field>`, `Set<Field>`, `Build() -> <Type> ! String` |
| `@BuilderDefault("expr")` | `field` | Uses Lin expression `expr` when the field is unset on `<Type>Builder` |
| `@DeriveEq` / `@Equals` | `struct`, `enum` | `pub fun Equals(self, other: <Type>) -> Bool` and `def <Type>: Eq` (`==` / `!=`) |

## Usage Example

In `src/main.lin`:

```lin
import derive { Debug; DebugMask; DebugSkip; Clone; Builder; BuilderDefault; DeriveEq }

@Debug
@Clone
@DeriveEq
pub enum Status {
	Active
	Code(I64)
}

@Debug
@Clone
@Builder
@DeriveEq
pub struct User {
	pub id: I64
	@BuilderDefault("\"alice\"")
	pub name: String
	@DebugMask
	pub secret: String
	pub nickname: ?String
	@BuilderDefault("[]")
	pub tags: List[String]
	@DebugSkip
	@BuilderDefault("0")
	pub internalRev: I64
}

pub fun Main() -> I64 {
	let user = match UserBuilder.New()
		.WithId(42)
		.WithSecret("s3cr3t-password")
		.WithTags(["admin", "lin"])
		.Build() {
		.Ok(u) => u
		.Err(err) => {
			Println(err)
			return 1
		}
	}

	Println(user.DebugString())
	// User{ id: 42, name: "alice", secret: "***", nickname: .None, tags: ["admin", "lin"] }

	Println(Status.Active.DebugString())
	// Status.Active
	Println(Status.Code(200).DebugString())
	// Status.Code(200)

	var copy = user.Clone()
	Println(if user == copy && user.Equals(copy) { "equal" } else { "diff" })
	// equal

	copy.tags.Push("extra")
	Println(if user == copy { "equal" } else { "isolated deep clone" })
	// isolated deep clone
	0
}
```

## Programmatic Snapshot API

`derive` can also be invoked directly in memory on `std.gen.Snapshot` or JSON snapshots:

```lin
import std.gen
import derive

fun InspectGenerated(snapshotJson: String) {
	match gen.ParseSnapshot(snapshotJson) {
		.Ok(snap) => {
			let res = derive.GenerateFromSnapshot(snap)
			let code = res.0
			let diags = res.1
			if diags.Len() == 0 {
				Println(code)
			}
		}
		.Err(err) => Println(err)
	}
}
```

## License

Apache-2.0
