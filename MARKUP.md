# _rtwtr_ markup

Unless otherwise noted, _rtwtr_-specific markup _follows_ the text it defines.

**sections**. _Sections_ are corresponding parts of the files which will be rendered and animated on separate screens or web pages. ***The files must have an equal number of sections.*** A section is punctuated by a `<sb/>` tag on a separate line.

**span**. The rtwtwr parser generates html that works with _spans_ of various classes to produce its animations/visualizations.

**shared span**. A run of one or more matching 'words' (as defined by word-diff) that is shared in both the a\_file and b\_file. The rendered positions of _shared spans_ in the a\_file become potential **anchors** or registration points for the units from the b\_file when they are faded in.

**unit**. Sequences of _spans_ that are either marked and matched as equivalent in the different _sections_ of the two files. ***Within each section there must be an equal number of units.*** _Units_ can be parsed out or marked up in a number of different ways:

* By default, _units_ are parsed out based on sentence-level punctuation, e.g.: `. or ? or !`

* _Units_ may be marked explicitly, using `<tb/>` tags. These have no effect on the rendered html. You can think of these tags as indicating a '**t**hought **b**reak'. ***If a `<tb/>` tag is added immediately after sentence-level punctuation, it is treated as redundant and ignored.***

* Sometimes, in one or other file there are _units_ which are more complex and have a greater extent than their corresponding _unit_ in the other file. These are marked with `<ub> ... </ub>` tag pairs. ***Currently, these tags should be placed on separate lines of text in the source `a and b` files.*** These tags have no effect on html.

In addition, the _rtwtr_ parser interprets a number of tags that can be added to (1) alert or improve word-diff output or (2) effect the way the page is rendered as html.

* If present, standard punctuation, e.g. `, or ; or : or —` is matched by word-diff and can thus 'rebase' the forward looking word-diff algorithm. When you are marking up the text, you may want to do something similar in the absence of standard punctuation. You can add any number of `<cb/>` tags for this purpose. Think of them as '**c**lause' or '**c**omma **b**reaks'. They are removed before rendering with no effect on html. 

* If you want to generate a new line in the _rendered_ html, you can use the standard `<br/>` or `<br />` html tag.

* If you want to generate a html-style paragraph break _within_ a _unit_ then you should use the _rtwtr_ `<pb/>` tag. This is because ***html `<p>` or `<p>...</p>` markup should not be used inside _rtwtr units_.*** 

`<pb/> = "paragraph" break.` As above, but on its own line in a source file with no delimiters. Renders the typographic _equivalent_ of a new `<p>` in html, but _note:_ actual `<p>` cannot occur _within_ **units**. An html `<p>`s may correspond with a units or may enclose multiple units but units may not enclose html `<p>`s.

`<ub></ub> A tag pair that overrides unit definition` That is, the visualization "units" for a screen or section. Needs to be a tag pair so as to be able to enclose (exceptionally) more than one `<cb/>` or `<pb/>` and or `<tb/>` and their shared spans. Currently opening and closing `ub` tags must be on separate lines of the text files.

`<sb/> = "screen" or "section" break.` On its own line in the source file. Marks generation and separate rendering of a new screen.
