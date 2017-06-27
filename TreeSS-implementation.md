### How can we implement TreeCSS in most/all tree-viz applications?

Since the [May 2017 workshop](https://github.com/OpenTreeOfLife/treeviz-workshop-2017/wiki) revealed general support for a tree-styling convention based on CSS, we should explore more about how this can be implemented with minimal burden on the developers of various tree-viz programs.

This includes more detail on how the [early NexSS spec](https://github.com/TreeViz/metastyle/wiki/NexSS-is-not-(quite)-CSS) can be expanded to include useful phylogenetic concepts in selectors and property values, e.g. `{NODE_ID}:clade-children {...}`, `edge-width: (support * 0.5)px;`. Also exploration of common CSS parsers (and generators of same like [ANTLR](https://github.com/antlr/antlr4).

### CSS parsers for popular languages

When implementing TreeSS, it's easiest to use an existing CSS parser for your preferred language. These typically provide lexing and parsing of modern CSS, exposing a rule-set (or equivalent) that your program . What remains is to walk this rule set, check its selectors against the current tree elements, and style them according to the listed properties and values.

- Python
    - [tinycss](https://tinycss.readthedocs.io/en/latest/) (used in [ETE proof-of-concept](https://github.com/TreeViz/metastyle#phylostylotastic))
    - [cssutils](https://pythonhosted.org/cssutils/)

- JavaScript
    - [css](https://www.npmjs.com/package/css/)
    - [rework](https://github.com/reworkcss/rework) might be helpful for, e.g., evaluating exressions
    - [css-js](https://www.npmjs.com/package/css-js)
    - [cssparser](https://www.npmjs.com/package/cssparser)
    - [parse-css](https://github.com/tabatkins/parse-css)
    - [JSCSSP](http://glazman.org/JSCSSP/) is pre-release, but promising

- R
    - [css.parser](https://www.rdocumentation.org/packages/highlight/versions/0.4.7/topics/css.parser)
      > A minimal (very limited) CSS parser included in the R `highlight` package.
    - [rvest](https://cran.r-project.org/web/packages/rvest/rvest.pdf)
      > Wrappers around the 'xml2' and 'httr' packages to make it easy to
        download, then manipulate, HTML and XML. [See the section titled 'CSS
        selector support' for details and limitations.]
    - [selectr](http://cran.cnr.berkeley.edu/web/packages/selectr/selectr.pdf)
      > Translates a CSS3 selector into an equivalent XPath expression. This allows
        us to use CSS selectors when working with the XML package as it can only
        evaluate XPath expressions. Also provided are convenience functions useful
        for using CSS selectors on XML nodes. This package is a port of the Python
        package 'cssselect' (<https://pythonhosted.org/cssselect/>).
    - [Rcssplot](http://cran.cnr.berkeley.edu/web/packages/Rcssplot/Rcssplot.pdf)
      [Rcssplot Examples](https://github.com/tkonopka/Rcssplot/wiki/Examples)
      > Provides a means to style plots through cascading style sheets.  This
        separates the aesthetics from the data crunching in plots and charts

_TODO: Do any of these "do more" to resolve selectors, automate property modifications, etc.?_

_TODO: Do these provide syntax-error reporting? or do they silently ignore unrecognized/unparseable stuff?_

_TODO: What about caching of matching elements, etc.? Do any parsers provide this?_

_TOOD: Incorporate all of the above into a simple comparison grid here!_

### ANTLR (or similar) to generate lexers and parsers for some target languages

[ANTLR](http://www.antlr.org/) is a powerful parser generator with runtime support for several popular languages. It includes a pretty comprehensive [CSS grammar](https://github.com/antlr/grammars-v4/tree/master/css3) that _might_ be useful if we need to add new keywords or elements for TreeCSS.

But generally speaking, we should try to use existing CSS parsers (above) instead. Most of our work will involve interpreting parsed TreeCSS and applying styles in the idiom of each runtime host (tree viewer). Note that ANTLR [doesn't currently support](https://github.com/antlr/antlr4/blob/master/doc/targets.md) some of our target languages, notably R.


### Building on existing (partial) CSS parsers?

For example, R has a few parsers (links above) that are quite limited, but might be extended.

***

_TODO: Include (or link to) a quick glossary of CSS terms (e.g. selector, rule, ruleset, cascade) and simple definitions._

_TODO: Outline types ("reading", "writing") and levels ("core", "full") of support for TreeSS)_

