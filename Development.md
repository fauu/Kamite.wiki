<!-- vim: set textwidth=80 colorcolumn=80: -->
<!-- markdownlint-configure-file
{
  "first-line-heading": { "level": 2 }
}
-->

## Technology

Kamite’s backend (including the control window GUI) is built with Java 19 (preview
featues enabled); its web server specifically—with [Javalin].

The client is built with TypeScript + [SolidJS][Solid].

[Javalin]: https://github.com/javalin/javalin
[Solid]: https://www.solidjs.com/

## Running for development

To compile and run the *backend*, run:

```sh
DEV=1 mvn compile exec:java -Dexec.args='--debug --controlWindow=false'
```

This requires Java 19.

To compile and run the *client*, run:

```sh
pnpm install
pnpm dev
```

Hot-reload version of the client is then served on port `3000`, while the
backend’s HTTP API endpoint runs on the usual configured program port
(`4110` by default).

## Development-specific config

```sh
dev {
  # Normally in dev mode the client is served separately using a dev server.
  # With the following option enabled, the client also will be served by the
  # backend from the client build done before compiling the program
  serveStaticInDevMode = false
}
```

## Config handling

The config file’s shape is defined in [`config/config.spec.hocon`][config-spec]
([specification format reference][config-spec-ref]). This file is used as the
basis for generating the `src/main/java/io/github/kamitejp/config/Config.java`
source file (not checked into VCS), which therefore must be done every time the
specification file changes. To generate the `Config.java`, run:

```sh
make gen-config
```

This also generates the `src/main/java/resources/known_config_keys.txt`
file (not checked into VCS either) that is included into the program JAR and
used at runtime to check user’s config for unknown keys.

## Code linting

`make lint-java`\
Analyzes the Java code with [PMD].

Beyond that, IntelliJ IDEA inspections are included, but they are work in
progress: many of the ones that we will want disabled are not yet disabled, and
for those that we will want to keep, a large part of the codebase has not been
fixed yet.

`make lint-ts`\
Typechecks the TypeScript code and lints it with eslint.

[config-spec]: /fauu/Kamite/blob/master/config/config.spec.hocon
[config-spec-ref]: https://github.com/carueda/tscfg/blob/main/README.md#configuration-spec
[PMD]: https://pmd.github.io/latest/

## Docs

[`README.md`](/fauu/Kamite/blob/master/README.md) and
[`CHANGELOG.md`](/fauu/Kamite/blob/master/CHANGELOG.md) are linted with
[markdownlint] (`make lint-docs`).

The Readme’s table of contents is generated with [mdtoc.rb].

[markdownlint]: https://github.com/DavidAnson/markdownlint/
[mdtoc.rb]: https://github.com/alexharv074/markdown_toc

## Textractor extension

The C++ source for the *Kamite Send* Textractor extension is placed under the
[`extra/textractor/src`][textractor-kamite-send-src] directory. The build
command is specified in the `textractor` target in the [`Makefile`][makefile].
[Zig] is used for compilation and linking.

[textractor-kamite-send-src]: /fauu/Kamite/blob/master/extra/textractor/src
[Zig]: https://ziglang.org/
[makefile]: /fauu/Kamite/blob/master/Makefile

