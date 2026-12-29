# blood-changelog

Release section lookup for Blood 0.0.26. The import namespace is `changelog`. Licensed under UPL 1.0.

## Usage

```blood
changelog.section(source,"1.2.3")
```

Look up the first matching level-two ATX heading using a bare or bracketed version followed by optional space-separated metadata. Return None when missing and Some of the trimmed body when found. Nested headings and ordinary fenced blocks remain in the body.

## Boundaries

This is a maintained Markdown convention, not a full CommonMark parser or release allocator. Do not treat the resulting Markdown as trusted HTML. Keep release authorization outside the library.

## Reproduce the contract

Use the official [Blood toolchain](https://github.com/anomalyco/blood/releases/tag/v0.0.26).
From an isolated checkout run the following commands.

```sh
blood pkg fetch
blood check
blood lint
blood test --engine vm
blood test
```

In a disposable copy, copy `probe.blood.txt` to `probe.blood`, then run
`blood build changelog.main -o probe` and
`./probe`.
The expected output is `- Add reports`. The probe checks one shared behavior, not complete cross-language equivalence.

For consumers pin the reviewed Git commit of [blood-changelog](https://github.com/marcuoli/blood-changelog).
Inspect the capability and FFI declarations in package.blood and the transitive lock before granting access.
Review the compiler release notes, bundled documentation, upstream security advisories and lockfile changes together before upgrading.
