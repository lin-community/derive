# derive

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin 零依赖 `std.gen` 源码生成器，为结构体与枚举提供 `@Debug`、`@Clone`、`@Builder` 与 `@DeriveEq`（`@Equals`）派生能力。

## 功能特性

- **`@Debug`（`DebugString(self) -> String`）**：为结构体（`User{ id: 42, name: "alice", secret: "***" }`）与枚举（`Status.Active`、`Result.Code(200)`）生成确定性调试格式化代码，支持 `I8..I64`、`ISize`、`U8..U64`、`USize`、`F32`、`F64`、`Bool`、`Char`、`String`（正确转义）、`?T`、`List[T]`、`Slice[T]`、`Array[T, N]`、按键排序的 `Map[K, V]`、`Result[T, E]`、元组及嵌套派生类型，并支持字段级 `@DebugSkip` 与 `@DebugMask`（`"***"` 或自定义掩码）。
- **`@Clone`（`Clone(self) -> <Type>`）**：生成深拷贝实现（`String.Clone()`、`List[T]`、`Map[K, V]`、`?T`、`Result[T, E]`、`Array[T, N]`、元组及嵌套结构体/枚举）。
- **`@Builder`（`<Type>Builder`）**：生成 `pub struct <Type>Builder`、`<Type>.Builder()`、`New()`、链式 `With<PascalField>(self, val)`、可变 `Set<PascalField>(var self, val)`、`@BuilderDefault(expr)` 字段默认值、`?T` 字段自动默认 `.None` 以及 `Build(self) -> <Type> ! String` 必填字段校验。
- **`@DeriveEq` / `@Equals`（`Equals(self, other: <Type>) -> Bool` + `Eq`）**：覆盖标量、`?T`、`List[T]`、`Map[K, V]`、结构体与枚举的深层结构相等比较，并自动集成 `def <Type>: Eq`（`==` / `!=`）。
- **清晰的 `std.gen` 诊断与纯内存引擎**：当 `@Builder` 标注在 `enum` 或不支持的结构上时输出带源码位置的 `std.gen.GenDiagnostic` 错误，并暴露 `GenerateFromSnapshot`、`GenerateFromJson`、`GenerateOutput` 与 `RunCli`。

## 安装与生成器配置

使用 `lin add` 添加依赖，并在 `lin.toml` 中注册 `phase = "sem"` 生成器入口：

```toml
[package]
name = "my_app"
entry = "src"

[[generators]]
name = "derive"
phase = "sem"
entry = "derive_gen.lin"
```

在项目根目录创建 `derive_gen.lin`：

```lin
import derive

pub fun Main() -> I64 {
	derive.RunCli()
}
```

添加并拉取依赖：

```bash
lin add lin-community/derive
lin fetch
```

## 支持的属性

| 属性 | 目标 | 生成的 API / 行为 |
| --- | --- | --- |
| `@Debug` | `struct`, `enum` | `pub fun DebugString(self) -> String` |
| `@DebugSkip` | `field` | 在 `DebugString()` 输出中排除该字段 |
| `@DebugMask` / `@DebugMask("...")` | `field` | 在 `DebugString()` 中将敏感值遮蔽为 `"***"`（或自定义掩码字符串） |
| `@Clone` | `struct`, `enum` | `pub fun Clone(self) -> <Type>`（深拷贝字符串、列表、映射、可选值及嵌套类型） |
| `@Builder` | `struct` | `pub struct <Type>Builder`、`<Type>.Builder()`、`New()`、`With<Field>`、`Set<Field>`、`Build() -> <Type> ! String` |
| `@BuilderDefault("expr")` | `field` | `<Type>Builder` 未设置该字段时使用 Lin 表达式 `expr` 作为默认值 |
| `@DeriveEq` / `@Equals` | `struct`, `enum` | `pub fun Equals(self, other: <Type>) -> Bool` 与 `def <Type>: Eq`（`==` / `!=`） |

## 使用示例

在 `src/main.lin` 中：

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

## 编程式快照 API

`derive` 也可在内存中直接针对 `std.gen.Snapshot` 或 JSON 快照调用：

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

## 许可证

Apache-2.0
