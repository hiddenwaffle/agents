---
name: ruby
description: Ruby idioms and Ruby linter use. Use when about to write or change Ruby code. Works with the writing-code guide at `~/.agents/guides/writing_code.md`.
---

# Ruby

Apply these along with the writing-code guide at `~/.agents/guides/writing_code.md`. Where the project's conventions or linter configuration differ, follow the project.

- Write idiomatic Ruby, such as `attr_reader` in place of hand-written getters; `name`, `name=`, and `valid?` in place of `get_name`, `set_name`, and `is_valid?`; `map`, `select`, or `sum` in place of building a result inside `each`; guard clauses in place of nested conditionals; `self.` only where Ruby requires it; and `return` only for early exits.
- Do not carry Java structure into Ruby. Use duck typing instead of interface modules or abstract base classes that only raise `NotImplementedError`. In classes you own, give each class its own method instead of branching on `is_a?`. Branching on type is fine for values that real callers pass as different core types, such as a Hash or a String. Use inheritance or a mixin when classes share real code.
- Use a module instead of a class with only class methods, plain methods instead of `define_method` or `method_missing`, and standard exceptions unless callers need to rescue yours separately. Use `Struct` for plain value holders. Use `Data` for value holders that should not change, but only when every Ruby version the project supports is 3.2 or later. Use a class when it models something you create instances of.
- That guide's defensive-code rule covers `rescue` and safe navigation (`&.`). In particular, do not hide errors behind a broad `rescue` or `x rescue nil`.
- Look for existing helpers in Ruby's standard library and the project's gems (in Rails, Active Support). `Gemfile.lock` shows which gems the project has, and `bundle info --path <gem>` shows where a gem's source is.
- The linter is usually `bundle exec rubocop` or `bundle exec standardrb`. RuboCop's safe autocorrect is `-a`. Never use `-A`, which also applies unsafe fixes. When passing file paths to RuboCop, add `--force-exclusion` so it still skips files the project's configuration excludes.
