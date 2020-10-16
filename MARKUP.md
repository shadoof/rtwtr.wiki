# _rtwtr_ markup

**sections**. _Sections_ are corresponding parts of the files which will be rendered and animated on separate screens or web pages. ***The files must have an equal number of sections.***

**span**. The rtwtwr parser generates html that works with _spans_ of various classes to produce its animations/visualizations.

**shared span**. A run of one or more matching 'words' (as defined by word-diff) that is shared in both the a\_file and b\_file. The rendered positions of _shared spans_ in the a\_file become potential **anchors** or registration points for the units from the b\_file when they are faded in.

**unit**. Sequences of _spans_ that are either marked and matched as equivalent in the different _sections_ of the two files. ***Within each section there must be an equal number of units.*** _Units_ can be parsed out or marked up in a number of different ways:

* By default, _units_ are parsed out based on sentence-level punctuation, e.g.: `. or ? or !`

* _Units_ may be marked explicitly, using `<tb/>` tags. These have no effect on the rendered html. You can think of these tags as indicating a '**t**hought **b**reak'. ***If a `<tb/>` tag is added immediately after sentence-level punctuation, it is treated as redundant and ignored.***

* Sometimes, in one or other file there are _units_ which are more complex and have a greater extent than their corresponding _unit_ in the other file. These are marked with `<ub> ... </ub>` tag pairs. ***Currently, these tags should be placed on separate lines of text in the source `a and b` files.***

In addition, the _rtwtr_ parser interprets a number of tags that can be added to (1) alert or improve word-diff output or (2) effect the way the page is rendered as html.

* If present, standard punctuation, e.g. `, or ; or : or —` is matched by word-diff and can thus 'rebase' the forward looking diff algorithm. When you are marking up the text, you may want to do this in the absence of standard punctuation. You can add any number of `<cb/>` tags for this purpose. Think of them as '**c**lause' or '**c**omma **b**reaks'. They are removed before rendering with no effect on html. 

* If you want to generate a new line in the _rendered_ html, you can use the standard `<br/>` or `<br />` html tag.

* If you want to generate a html-style paragraph break _within_ a _unit_ then you should use the _rtwtr_ `<pb/>` tag. This is because ***html `<p>` or `<p>...</p>` markup should not be used inside _rtwtr units_.*** 

`<pb/> = "paragraph" break.` As above, but on its own line in a source file with no delimiters. Renders the typographic _equivalent_ of a new `<p>` in html, but _note:_ actual `<p>` cannot occur _within_ **units**. An html `<p>`s may correspond with a units or may enclose multiple units but units may not enclose html `<p>`s.

`<ub></ub> A tag pair that overrides unit definition` That is, the visualization "units" for a screen or section. Needs to be a tag pair so as to be able to enclose (exceptionally) more than one `<cb/>` or `<pb/>` and or `<tb/>` and their shared spans. Currently opening and closing `ub` tags must be on separate lines of the text files.

`<sb/> = "screen" or "section" break.` On its own line in the source file. Marks generation and separate rendering of a new screen.

# git word diff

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
