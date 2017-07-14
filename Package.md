To create a package named *Foo*, you make a directory of the following structure.
```
- Foo
 - src
 - Spec.sml
```

The file `Spec.sml` contains a specification of the package. It at least includes its name, version and library dependencies. When under the root "Foo" directory, a `mi build` command should download external dependencies to the `lib` directory (it will be created if not existed).