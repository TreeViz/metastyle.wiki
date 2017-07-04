A "stretch goal" of TreeSS is to define values in terms of other units, or tree attributes, etc. This would provide an easy way to map (e.g.) a node's support value to its size:

```css
.node[support < 0.5] {
	size: support * 10px;
}
```

N.B. **CSS expressions (aka "dynamic properties") have long been deprecated**, even in browsers that introduced them, apparently in favor of using Javascript. Should this give us pause?
> Dynamic properties (also called "CSS expressions") are no longer supported in Internet Explorer 8 and later, in IE8 Standards mode and higher. This decision was made for standards compliance, browser performance, and security reasons. ... Other dynamic properties with more specific uses can generally be replaced with standard JavaScript. [[source](https://msdn.microsoft.com/en-us/library/ms537634(v=vs.85).aspx)]

**Would expressions potentially ruin performance?** Since some properties are dependent on others, they might need frequent recalculation. But maybe we always assume a total refresh of all styles.

In any case, we can't dodge this challenge. Some of our [core use cases](_TODO:link to top ten!_) require styles that depend on tree properties. We might consider extending the newer [`attr`](https://www.w3.org/TR/2013/CR-css3-values-20130730/#attr) and [`calc`](https://www.w3.org/TR/2013/CR-css3-values-20130730/#calc) functions in [CSS3](https://www.w3.org/TR/2013/CR-css3-values-20130730/#functional-notation), esp. so each can refer to adjacent elements, e.g. an edge's target node:

```css
.edge[support < 0.5] {
	thickness: calc( node.support * 10px );
}
```
If we can't handle something like this, we'd need to add scripting support (JS or otherwise) as a requirement. It's probably better for our **property-resolution code** to conflate closely-related elements. So looking for 'support' on an edge would ultimately check its adjacent node (and perhaps the tree?) as a last resort. We do some of this now [in the ETE proof-of-concept code](https://github.com/TreeViz/metastyle/blob/f10f89a7def300aa9e9f16b29a49595b327da1a1/pstastic.py#L553-L568), but it doesn't yet consider phylogenetic relationships when looking for a matching property.