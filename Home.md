Examples for [RSpec clone](https://github.com/cyril/r_spec-clone.rb), each one a spec file you can run, with what it writes. The [README](https://github.com/cyril/r_spec-clone.rb#readme) is the reference: what the clone does, its matchers, its differences from RSpec. The pages here show it at work.

Each example is a file, `spec/NAME_spec.rb`, shown whole, so the line numbers of the report are those of the code block. The outputs were written by Ruby 4.0: Ruby 3.3 writes a Hash as `{:foo=>1}` and a backtrace with backticks.

- [Expectation example](Expectation-example): `expect`, `to` and `not_to`, with a value or a block.
- [Let example](Let-example): helpers, parameters, `super`, and the absence of memoization.
- [Subject and its example](Subject-and-its-example): `subject`, `is_expected`, `its` with arguments.
- [Before block example](Before-block-example): hooks, nested and several in one group.
- [Context example](Context-example): what a child process keeps for itself.
- [Pending example](Pending-example): examples written for later.
- [Expecting errors example](Expecting-errors-example): `raise_exception` with a class, a message, a pattern.
- [Change example](Change-example): the five forms of `change`.
- [Custom matcher example](Custom-matcher-example): any object with `match?` and `to_s`, Fix specifications included.
- [Reading the report](Reading-the-report): the four outcomes, the frames of an error, the exit status.
- [Project setup](Project-setup): a spec helper, a Rakefile, running one file or all of them.
- [Cheat sheet](Cheat-sheet): every word and every matcher on one page.
- [Coming from RSpec](Coming-from-RSpec): what to write instead of what RSpec has.
