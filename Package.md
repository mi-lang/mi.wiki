To create a package named *Foo*, you make a directory of the following structure.
```
- Foo
 - src
 - Spec.sml
```

The file `Spec.sml` contains a specification of the package. It at least includes its name, version and library dependencies. When under the root `Foo` directory, a `mi build` command should download external dependencies to the `lib` directory (it will be created if not existed).

A minimal example of `Spec.sml` is shown below.
```sml
structure Spec =
struct
  val name = "test"
  val version = "0.1"
  local
    val concatLines = String.concatWith "\n"
  in
    val description =
      concatLines
      [
      "Just a test library",
      "Another line of description"
      ]
  end
  val dependencies =
    [
    ("json", "git://github.com/mi-lang/json")
    ]
end
```