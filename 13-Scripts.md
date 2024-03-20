# `Scripts`

> [!NOTE]
> This is to help developers working on this package.  
> None of this information is needed if you are just using the package.

Run scripts from root level.

```bash
# Compile all src code into a bundle in build/ directory.
$ npm run build
```

```bash
# Part of 'build' and it bundles the typescipt declarations into a single bundle.d.ts file.
$ npm run build:dts
```

```bash
# Part of build and it removes directories and files before the build.
$ npm run clean:prebuild
```

```bash
# Part of build and it removes directories and files after the build.
$ npm run clean:postbuild
```

```bash
# Used to package the code before a release.
$ npm run pack
```

```bash
# Updates the version in package.json by patch before a release.
$ npm run bump:patch
```

```bash
# Updates the version in package.json by minor before a release.
$ npm run bump:minor
```

```bash
# Updates the version in package.json by major before a release.
$ npm run bump:major
```