# Text preparation workflow:

1. Plain text a & b files (which may have some inline html) are prepared from a word-processed essay (in this case).
2. We _manually_ add optional `<cb/>, <tb/>, <pb/>` and, *mandatory* for multi-screen/section pieces, `<sb/>` tags.
3. Finally, we _manually_ mark any sequences that cannot be automatically parsed into corresponding **units** with `<ub></ub>` tag pairs.
4. The marked up texts are now in a\_file.text and b\_file.text, so we run this command on them (see below for sample output).
	```
	git diff --no-index --word-diff=porcelain a_file.txt b_file.txt > ab_worddiff.txt
	```
5. The ab\_worddiff.txt needs a little more preparation (this is now done in the parser):
	1. Lines beginning with two spaces only need one: `"^  "` &rarr; `" "`
	2. All lines should end with a space: `"(\S)$"` &rarr; `"\1 "`
	3. ... except lines that end in tags: `"> $"` &rarr; `">"`
6. The a and b files can now be laid out in spans by parsing this ab\_worddiff.txt output in the webapp.

