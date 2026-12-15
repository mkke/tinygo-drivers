## Communication style
Use a simple direct communication style when you speak to the operator.

## Building with the mallorn TinyGo fork
`make smoke-test` runs `$(TINYGO)`, `tinygo` unless set. On this machine every build names Homebrew's compiler and the mallorn TinyGo fork as its root:
`make smoke-test TINYGO=/opt/homebrew/opt/tinygo/libexec/tinygo TINYGOROOT=~/git/tinygo`.
The `tinygo` on PATH is a Homebrew script that sets Homebrew's own root and ignores `TINYGOROOT`. `~/git/tinygo/MallornFork.md` describes the fork.

## Comments
Use simple direct communication for content outside of the code like comments, PR descriptions, PR titles, commit messages, and issues.

Generally omit extra redundant comments. If a comment is absolutely needed, always keep it brief, no more than 2 lines. Avoid extra use of colons, semicolons, and dashes. When comments are required due to some specific requirements, include a reference such as to a datasheet or other definitive source to explain why this is the case, including the chapter/section number, page number, and/or URL.

## No coding tool attributions
Never add "created by XXX" or any other attributions from coding tools to any PRs, issues, comments, or anywhere else.
