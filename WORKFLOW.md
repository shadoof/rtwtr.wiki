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

# git word-diff

`git diff --no-index --word-diff=porcelain a_file.txt b_file.txt > ab_worddiff.txt`

**Output from run on page 1 for parsing:**

```
diff --git a/a_file.txt b/b_file.txt
index b7fa63d..b35b1e0 100644
--- a/a_file.txt
+++ b/b_file.txt
@@ -1,40 +1,27 @@
 This 
-“writing through” of Vilém Flusser’s ‘The Future of Writing,’ reconfiguring it so as to become John Cayley’s ‘The Future of Language,’
+essay
  will not consider 
+the
  problems concerning
-any possible future for
  the 
-teaching or philosophizing
+future
  of 
-an
+teaching the
  art of 
-language
+writing
  in the face of the growing importance of 
-non- or anti-linguistic
+nonliterate
  messages in our surroundings, although those problems 
-have already
+will
  become 
-significant
+ever more important both
  in the so-called developed 
-countries.
+countries and in societies where illiteracy is still widespread.
~
 <ub>
~
 Instead, it proposes to consider a tendency that underlies those problems: namely, the tendency 
-to deny or distrust the fundamental linearity of language (as perceptible phenomenon)
+away from linear codes such as writing
  and toward 
-multi-dimensional
+two-dimensional
  codes such as photographs, films,
-TV, screen-based graphic design in the service of social
  and 
-socialized media, and, generally,
+TV,
  a 
-conception of art and aesthetics
+tendency
  that
-is dominated by visuality, by so-called “fine” as “visual” or “plastic” art even as and when this world of art embraces the conceptualism or “post-medium condition” which could, in principle if not in practice, be extended to the arts of language.
~
-This distrust and denial
  may be observed
-everywhere
  if one glances even superficially at the codified world that surrounds us.
-Literature is $50bn behind art.
~
-The MoMAs in every province and metropolis are stuffed to their gills with hipsters, gleeful families and young “artists” while fewer and fewer deserted book malls provide desultory subterranean spaces for retiree reading groups.
~
 </ub>
~
 The 
-“future”
+future
  of 
-language, or rather,
+writing,
  of 
-those gestures
+that gesture
  which 
-align
+aligns
  symbols to produce 
-our shared, collective, readable utterances,
+texts,
  must be seen against the background of 
-a long-standing tendency to distrust their alignment.
+that tendency.
~
 <sb/>
~
```
