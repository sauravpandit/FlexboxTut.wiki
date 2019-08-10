What is flexbox?
Flexbox is new CSS display model for markup. Initially we had block, block-inline and inline. The flexbox box model is addition to that. It let us place our content inside container and also help us to order them. Using flexbox it is easy to create grid.

Browser Support for Flexbox?
For any css or html element support we can refer [caniuse](https://caniuse.com/)
Flexbox was introduced around 2009 and another specification came out around 2012. For supporting old browser we can try browser specific style
`-webkit-box, moz-box, ms-flex`
The new feature use `-flex`

How do I use Flex?
For using flexbox we have have a root container which should have style flex. If we only put flex as display for parent then all the child element will be aligned in a row and it will fill automatically from left
`.container{`
    `display: flex;`
`}`

Flexbox principal
Flexbox has two axis vertical and horizontal. The direction how element will be aligned inside flexbox is determined by **flex-direction** The default value is row. The element inside flex is ordered and then ordering is based on child number
flex-direction:row
flex-direction:row-reverse
flex-direction:column
flex-direction:column-reverse

**flexcontainer**: The parent element which will content one or more child

**flexitem**: Child element inside flex