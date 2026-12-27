# what is preferred, using ent cli installed or from project

> **Source:** [www.google.com](https://www.google.com/search?q=what+is+preferred%2C+using+ent+cli+installed+or+from+project&sca_esv=e1affd90b3af16bf&sxsrf=AKL5yDgEUrvNVLZ3XULfUrsdHtl0-fvXqw%3A1798392826870&source=chrome.ob&fbs=ACAhTvwdifjn2dKXmjtOfBxVFl_k7xB_bJXhWBZp-REbIUHBWOp3CYiB4qKOY0dV7v7979NSd1v4STFn0mDYY346TlrUAoPA9pe4zEGs7jquRZoh90W8-EzpeHhpS29m8tPJSD0I-7QT0WR08jwbtqf0XTXXkH9H7NNBl9qyKTVUzS5n8Qwo00X3er5IYZ8ewr9iztgitUh0&aep=1&ntc=1&cs=0&sa=X&ved=2ahUKEwjSqvKsj_SYAxUlBdsEHUIUI4IQ2J8OegQIFhAD&atvm=2&biw=1391&bih=921&dpr=1&mstk=AUtExfBy7zAABkHMTtrzQvjo5H6fD6aQDUSS1-Ur63rVM2eD7bNTpQajS2ZDZgn9Qn0onIU5CK2-TeQ4BK-ncrH6KSOR4kUFpxJOjodtJizoR67brGF6Pf-KINIbDk8GouDeNSMYAh_ezAtskhXEHEP61uspCe2X9Z9BMvSwcydRqml_k9WxAEd8OuTUys6R1do904ttToaXYNEhGUp09JTOqzBJ96p-Jps9b7L0zQMhQrx3q9Zc4F-AbIh7mN3D10UIISx5w5nBO_vNwmm6mPl-eg7ky7N75BPuVwDnkARrUEJnxMm89VL3Ykju-x8lwNnjMPd5vVSVGICwqauTyyYCmkflKiON5Z_aqAAfA9P3A0XVQXjCPCWOrZyJRr3J73BfBzc8juN-jqEN3cZdbTxhEe7Jc1BEl8BMwQ&csuir=1&mtid=_Usxa-LHEt-Sxc8PjL7WqQk&udm=50)
> **Captured:** 2026-12-27
> **Mode:** clean

---

## AI Mode conversation: what is preferred, using ent cli installed or from project

what is preferred, using ent cli installed or from project

### AI Mode reply for what is preferred, using ent cli installed or from project

**Running**

**directly from your project's dependencies (`go run -mod=mod entgo.io/ent/cmd/ent` or via `go generate`) is the preferred approach**.<https://github.com/ent/ent/blob/master/doc/md/code-gen.md>

I recommend this setup for almost every Go project because it pins the code generator to the exact version of the `ent` runtime listed in your `go.mod` file.

Why Project-Scoped Execution Wins

- **Version consistency.** Your generated code will never drift out of sync with the `entgo.io/ent` runtime package imported by your application.
- **Zero setup for teammates and CI.** Anyone cloning the repository—as well as your CI/CD pipelines—can run `go generate ./...` immediately without needing to manually install or update a global binary.
- **Multi-project safety.** If you work on multiple repositories that use different versions of Ent, a globally installed CLI will cause version conflicts or unexpected schema diffs.<https://entgo.io/docs/ci/>

How to Set It Up

The official

recommends placing a `generate.go` file inside your `ent/` directory:<https://entgo.io/docs/code-gen/>

go

```
package ent

//go:generate go run -mod=mod entgo.io/ent/cmd/ent generate ./schema
```

Use code with caution.

Whenever you update a schema, run `go generate ./ent` from your project root. (Note: In newer Go versions, you can also track `entgo.io/ent/cmd/ent` as a `tool` directive in `go.mod` and run `go tool ent`, which offers the same version-pinning benefits with slightly faster execution.)

Comparison: Project vs. Global Install

| Factor | From Project (`go run` / `go generate`) | Globally Installed (`go install`) |
| --- | --- | --- |
| **Version Sync** | Locked to `go.mod` | Manual updates required |
| **CI/CD & Team Onboarding** | Works out of the box | Requires extra setup steps |
| **Execution Speed** | Slightly slower on cold cache | Instant |
| **Best Use Case** | Code generation (`generate`) | One-off scaffolding (`ent new`) |

Comparison: Project vs. Global Install

When Global Installation Makes Sense

Installing the CLI globally (`go install entgo.io/ent/cmd/ent@latest`) is still handy for quick, one-off commands like `ent new User` when bootstrapping a brand-new schema file, though running `go run -mod=mod entgo.io/ent/cmd/ent new User` works just as well without polluting your global `$GOBIN`.<https://entgo.io/docs/getting-started/>

If you'd like help tailoring your setup, let me know:

- Your **Go version** (to see if the newer `go tool` directive fits your workflow)
- Whether you are integrating **Ent extensions** (such as GraphQL/gqlgen or custom templates via `entc.go`)

I can provide the exact configuration files for your setup.

Copied to clipboardFailed to copy to clipboard. Try again later.

## Shared

0 files

- entgo.io

    Introduction | ent

    2 Nov 2024 — run \`ent generate\` or \`go generate ./ent\` to generate \`Client\`, \`Tx\`, CRUD builders, entity structs, constants/predicates, \`migrat...
- entgo.io

    Setting Up

    2 Nov 2024 — This guide is intended for first-time users who want instructions on how to set up an Ent project from scratch. After installing t...
- GitHub

    ent/doc/md/code-gen.md at master · ent/ent - GitHub

    One of the options for achieving this is asking go generate to use ・ go.mod file when running ent . If your project does not use G...
- entgo.io

    Continuous Integration

    29 Jul 2024 — Verify all generated files are checked in Simply add a file named \`.github/workflows/ent-ci.yaml\` in your repository: Run whenever...
- entgo.io

    Quick Introduction - ent

    21 Jul 2024 — ent is a simple, yet powerful entity framework for Go, that makes it easy to build and maintain applications with large data-model...

    ![](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRADLBE6sDWwReRNQXySQRwIrR501ZEU03GQOugRtzoYjNzJy8e9yLKJ-uq1j8tybUrRCRBDJiq4YT-u4BtBbn8cf0ttwU_8MWmbMXb)
- Boot.dev

    Go Run vs Go Build vs Go Install - Boot.dev

    31 Jul 2026 — The go install command compiles and installs a package or packages on your local machine for your personal usage.

    ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT972py0tPlSu57w29Lo9RJCq8wUXoYd2V5eqSFfHn4tpl77zlh17bYQVHJFUMiGfT7QxYASSHa8jNTv71DPwsV2NJ0plz03kyZy1-5)

Show all

Manage your favorites

tool directive

### AI Mode reply for tool directive

**Using Go's `tool` directive (introduced in Go 1.24) is the cleanest, most modern way to manage and run the `ent` CLI.**

It gives you the version-pinning guarantees of running from your project while avoiding the need for a separate `tools.go` workaround file and offering faster execution through Go's build cache.

1\. Add `ent` as a Tool

Run the following command in your project root to register the CLI in your `go.mod` file:

bash

```
go get -tool entgo.io/ent/cmd/ent@latest
```

Use code with caution.

This adds a `tool` block to your `go.mod` file:

go

```
module your-project

go 1.24

tool entgo.io/ent/cmd/ent
```

Use code with caution.

*(Note: Make sure the version of `entgo.io/ent` in your `require` block matches the version used by the tool—`go get -tool` will align them automatically).*

2\. Update Your `generate.go`

Instead of `go run -mod=mod ...`, update your `ent/generate.go` file to invoke `go tool`:

go

```
package ent

//go:generate go tool ent generate ./schema
```

Use code with caution.

3\. Usage

You can now run `ent` commands anywhere in your project using `go tool ent`, or trigger code generation as usual:

- **Generate code:** `go generate ./ent`
- **Create a new schema:** `go tool ent new User`
- **Upgrade the tool:** `go get -tool entgo.io/ent/cmd/ent@latest`

Why This Is Better Than `go run -mod=mod`

- **No `tools.go` boilerplate:** Previously, keeping a CLI dependency from being stripped by `go mod tidy` required creating a dummy `tools.go` file with `//go:build tools` imports. The `tool` directive handles this natively.
- **Cached binary:** `go tool` caches the compiled executable in Go's build cache, making subsequent `go generate` runs noticeably faster than `go run -mod=mod`.

Would you like to see how to adapt this `go tool` setup if you are using **custom `entc.go` extensions** (like `entgql` or `entoas`), or are you ready to go with the standard schema generation?

Copied to clipboardFailed to copy to clipboard. Try again later.

## Shared (2)

0 files

Show all

Manage your favorites

custom entc.go extensions

### AI Mode reply for custom entc.go extensions

When using a custom `entc.go` file (for extensions like `entgql` or `entoas`), **you don't need the `tool` directive for code generation because `entc.go` invokes the `entgo.io/ent/entc` package directly as a standard Go library.**

How `entc.go` Works with `go.mod`

Because `entc.go` is compiled as part of your project (using a `//go:build ignore` tag), `go mod tidy` automatically tracks `entgo.io/ent` and any extension packages directly in your `go.mod` `require` block.

1\. Configure `ent/entc.go`

Create `ent/entc.go` to configure your extensions (such as `entgql`):

go

```
//go:build ignore

package main

import (
	"log"

	"entgo.io/contrib/entgql"
	"entgo.io/ent/entc"
	"entgo.io/ent/entc/gen"
)

func main() {
	ex, err := entgql.NewExtension(
		entgql.WithSchemaGenerator(),
		entgql.WithSchemaPath("./schema.graphql"),
		entgql.WithConfigPath("./gqlgen.yml"),
	)
	if err != nil {
		log.Fatalf("creating entgql extension: %v", err)
	}
	if err := entc.Generate("./schema", &gen.Config{}, entc.Extensions(ex)); err != nil {
		log.Fatalf("running ent codegen: %v", err)
	}
}
```

Use code with caution.

2\. Update `ent/generate.go`

Point `go:generate` directly to `entc.go`:

go

```
package ent

//go:generate go run -mod=mod entc.go
```

Use code with caution.

Where the `tool` Directive Still Helps

While `entc.go` handles code generation, keeping `tool entgo.io/ent/cmd/ent` in your `go.mod` is still useful if you want to scaffold new schema files without installing the CLI globally:

bash

```
go tool ent new User
```

Use code with caution.

*(Note: If you use `gqlgen` alongside `entgql`, you can also register `https://github.com` via `go get -tool` and chain `//go:generate go tool gqlgen generate` right below `entc.go` in your `generate.go` file).*

If you're using a specific extension, let me know which one (e.g., **entgql**, **entoas**, **entproto**, or **custom templates**) so I can share the exact `entc.go` boilerplate and feature flags for it.

Copied to clipboardFailed to copy to clipboard. Try again later.

## Shared (3)

0 files

Show all

Manage your favorites

## Shared (4)

0 files
