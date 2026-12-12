---
name: Code Comments
description: "Comment discipline — keep comments to a strict minimum."
applyTo: "**/*.cs,**/*.fs,**/*.vb,**/*.razor,**/*.cshtml,**/*.ts,**/*.tsx,**/*.js,**/*.jsx,**/*.mjs,**/*.cjs,**/*.vue,**/*.svelte,**/*.py,**/*.go,**/*.rs,**/*.java,**/*.kt,**/*.kts,**/*.swift,**/*.c,**/*.cc,**/*.cpp,**/*.cxx,**/*.h,**/*.hpp,**/*.rb,**/*.php,**/*.scala,**/*.sh,**/*.bash,**/*.zsh,**/*.ps1,**/*.sql,**/*.dart,**/*.lua,**/*.html,**/*.css,**/*.scss,**/*.less,**/*.yml,**/*.yaml,**/*.toml,**/*.ini,**/*.cfg,**/*.conf,**/*.jsonc,**/*.json5,**/*.xml,**/*.csproj,**/*.props,**/*.targets"
---

# Code Comments

Limit the amount of comments in code to a strict minimum. Almost never add comments.

Add comments only when they provide essential information that cannot be easily inferred from the code:
- Non-trivial logic or subtle implementation details
- Non-obvious design decisions, invariants, or constraints
- Function arguments, class definitions, or class members whose purpose is not self-explanatory

Do not add comments that merely restate what the code does. Prefer clear naming and straightforward implementation.

When a comment no longer matches the code, rewrite it in final form rather than appending a correction.

Before finalizing changes, review all newly added comments and remove any that do not provide meaningful additional information.

Preserve existing comments outside your change scope — do not edit or remove what the current work does not touch.
