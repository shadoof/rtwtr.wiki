# _rtwtr_ markup

_rtwtr_ works by visualizing and animating differences between corresponding parts of two different texts. _rtwtr_ expects to find matching _units_ in the two texts. By default, it looks for corresponding sentences. What if the number of sentences in the two texts is not the same? _rtwtr_ provides a set of markup tags, primarily to establish matching units, but also to control some aspects of the textual layout.

Here, in summary, are the extra tags that _rtwtr_ recognizes:

### _rtwtr_-specific tags

_Unit_-defining, with no effect on html:

* `<tb/>` Thought Break: marks a _unit_.
* `<ub>...</ub>` Marks a unit and _overrides_ any other unit-level punctuation or markup _within_ this _unit_.

Significant for the algorithm that finds differences between the texts, and/or having an effect on html rendering:

* `<cb/>` Comma or Colon or Clause Break: used to improve or alter word-diff behavior.
* `<br/>` As in html: renders a new line.
* `<pb/>` Paragraph Break: render an html-style paragraph break.
* `<sb/>` Section Break: mark the end of a section.

Here is a brief example of text marked up for _rtwtr_ followed by more detailed explanation of _rtwtr_ markup conventions.

a_file | b_file
-|-
Here\<cb/> is a brief example of text marked up for \<i>rtwtr\</i> followed by markup conventions and details.<br/>\<ub><br/>The unit above is defined by the full-stop sentence-level punctuation. But this unit has more than one sentence in it. Nonetheless, it will match the corresponding single-sentence unit in the b_file.<br/>\</ub><br/>And this sentence has been\<tb/> divided into two units by so-called thought-break tags, the final one here, redundant.\<tb/><br/>There are five units, count ’em, in this section.<br/>\<sb/> | In this table\<cb/> is a short example of text marked up for \<i>rtwtr\</i> followed by more detailed explanation of \<i>rtwtr\</i> markup conventions.<br/>\<ub><br/>The unit above is one sentence and so is this one; it will match the corresponding multi-sentence unit in the a_file, and should have matching markup.<br/>\</ub><br/>And this sentence is on its own.\<pb/> Its thought was divided and it will even get its own paragraph in the rendered visualization.<br/>There are five units in both texts.<br/>\<sb/>

### _rtwtr_ markup in detail

Unless otherwise noted, _rtwtr_-specific markup _follows_ the text it defines.

**sections**. _Sections_ are corresponding parts of the files which will be rendered and animated on separate screens or web pages. ***The files must have an equal number of sections.*** A section is punctuated by a `<sb/>` tag on a separate line.

**span**. The _rtwtr_ parser generates html that works with _spans_ of various classes to produce its animations/visualizations.

**shared span**. A run of one or more matching 'words' (as defined by word-diff) that is shared in both the a\_file and b\_file. The rendered positions of _shared spans_ in the a\_file become potential **anchors** or registration points for the units from the b\_file when they are faded in.

**unit**. A _unit_ is a run of text that is either matched or marked as correspondent within the distinct _sections_ of the two files. ***Within each section there must be an equal number of units.*** After parsing, a _unit_ becomes a sequence of one or more _spans_. _Units_ can be parsed out or marked up in a number of different ways:

* By default, _units_ are parsed out based on sentence-level punctuation, e.g.: `. or ? or !`

* _Units_ may be marked explicitly, using `<tb/>` tags. These have no effect on the rendered html. You can think of these tags as indicating a '**t**hought **b**reak'. ***If a `<tb/>` tag is added immediately after sentence-level punctuation, it is treated as redundant and ignored.***

* Sometimes, in one or other file there are _units_ which are more complex or contain unit-level punctuation/markup and/or have a greater extent than their corresponding _unit_ in the other file. These are marked with `<ub> ... </ub>` tag pairs. ***Currently, these tags should be placed on separate lines of text in the source `a and b` files.*** These tags have no effect on html.

In addition, the _rtwtr_ parser interprets a number of tags that can be added to (1) alter or improve word-diff output or (2) affect the way the page is rendered as html.

* If present, standard punctuation, e.g. `, or ; or : or —` is matched by word-diff and can thus 'rebase' the forward looking word-diff algorithm. When you are marking up the text, you may want to do something similar in the absence of standard punctuation. You can add any number of `<cb/>` tags for this purpose. Think of them as '**c**lause' or '**c**omma **b**reaks'. They are removed before rendering with no effect on html. 

* If you want to generate a new line in the _rendered_ html, you can use the standard `<br/>` or `<br />` html tag.

* If you want to generate a html-style paragraph break _within_ a _unit_ then you should use the _rtwtr_ `<pb/>` tag. This is because ***html `<p>` or `<p>...</p>` markup should not be used inside _rtwtr units_.*** (On the other hand, explicit html paragraphs in the source files can enclose any number of _rtwtr units_.)
