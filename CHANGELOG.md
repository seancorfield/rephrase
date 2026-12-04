# Change Log

1.0.8 in progress
* Add tests for `org.corfield.rephrase.nrepl/middleware`.
* Add `bb test --clj` option to specify Clojure version to test against.
* Update dev/test deps.

1.0.7 -- 2026-09-29
* Add `org.corfield.rephrase.nrepl/middleware` for use by CLI tooling.

1.0.6 -- 2026-09-15
* Full support for Babashka (requires 1.13.222 or later).
* Full support for Jolt (requires 0.8.8 or later).
* Switch build to `bb`.

1.0.5 -- 2026-09-13
* Handle `nil` exception messages (slightly) better.
* Expand README to help beginners get started with `rephrase` in their IDE/REPL via [#3](https://github.com/seancorfield/rephrase/pull/3) from [@lread](https://github.com/lread).
* Update dev/test deps.

1.0.4 -- 2026-08-05
* Fix handling of messages where `:clojure.error/class` is missing (or `nil`).
* Update dev/test deps.

1.0.3 -- 2026-06-05
* Some rephrasing improvements around function calls.

1.0.2 -- 2026-05-21
* Switch `nrepl/nrepl` to `optional` as a test for cljdoc.org.

1.0.1 -- 2026-05-21
* Update `pom.xml` to add `nrepl/nrepl` as a `provided` dependency so cljdoc.org can process the project.

1.0.0 -- 2026-05-19
* Initial public release.
