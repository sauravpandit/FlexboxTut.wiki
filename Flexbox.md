What is flexbox?
Flexbox is new CSS display model for markup. Initially we had block, block-inline and inline. The flexbox box model is addition to that. It let us place our content inside container and also help us to order them. Using flexbox it is easy to create grid.

Browser Support for Flexbox?
For any css or html element support we can refer [caniuse](https://caniuse.com/)
Flexbox was introduced around 2009 and another specification came out around 2012. For supporting old browser we can try browser specific style
`-webkit-box, moz-box, ms-flex`
The new feature use `-flex`

**Flexbox Game : https://flexboxfroggy.com/**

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

In flexbox we mainly deal with two type of styling one is flexcontainer and another is flexitem
**flexcontainer**: The parent element which will content one or more child

**flexitem**: Child element inside flex

If we put our content inside flexbox then **float** does not work. If we add the following style in container element then also the child element will be put along horizontal axis from left to right. The child element will ignore all float property.

`.container{`
    `display: flex;`
    `flex-direction: row;`
    `float: right;`
    `border: 1px solid #ffffff;`
    `width: 100%;`
`}`

Flex direction row reverse : In row reverse the child element will be placed along horizontal axis but from right to left

`.container{`
    `display: flex;`
    `flex-direction: row-reverse;`
`}`

Flex Direction column : In this direction the the main axis will be the Y-axis and element will stacked upon each other from top to bottom. The child element will occupy the whole width of the container 
 
`.container{`
    `display: flex;`
    `flex-direction: column;`
`}`

Flex direction column reverse : In this case the element will be organized from bottom to top

`.container{`
    `display: flex;`
    `flex-direction: column-reverse;`
`}`

## Justify Content
Justify content works more like text alignment property. It help us to align content along main axis. To understand this we have to understand that from where a flexbox start. It depends on what direction we have chosen, if we choose row then it will start from left if column then it will be from top.

**start**: It will put child element from start of flexbox. This is default value

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row-reverse;`
    `/* height: 100vh; */`
    `justify-content: flex-start;`
`}`

**end**: It will push the element to the end of the container with same element order based upon flex direction.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row;`
    `width: 100%;`
    `/* height: 100vh; */`
    `justify-content: flex-end;`
`}`

**center**: It keep the elements in middle of the axis based on flex direction at the same time order will be maintained.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: column-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content: center;`
`}`

**space-around**: This will put space around the element so that element can spread throughout the axis based on direction. It will keep same space to both left and right of the container.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: column-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content: space-around;`
`}`

**space-between**: It is almost same like space-around but space-between does not keep space to the both end.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: column-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content: space-between;`
`}  `

## Align Items along cross axis 
The cross axis is the axis opposite to the flex direction. If we choose row or row-reverse then cross axis will be the Y axis. we use align-items

**stretch** : This means item will spread all over the cross axis. this default value

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content:space-between;`
    `align-items: stretch;`
`} `

**flex-start** : Item will move towards start of cross axis

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content:space-between;`
    `align-items: flex-start;`
`}`

**flex-end**: Items will move toward end of cross axis

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content:space-between;`
    `align-items: flex-end;`
`}`

**center**: Item will be placed along the center of cross axis.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content:space-between;`
    `align-items: center;`
`}`

**baseline**: Align items according to the flexbox item's baseline. A common example is flexitem with different font size, in that case item will be aligned in such a way that the baseline of all elements will be in same line.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row-reverse;`
    `/* width: 100%; */`
    `height: 100vh;`
    `justify-content:space-between;`
    `align-items: baseline;`
`}`

## Multiple rows and wrapping inside flex container
What will happen if our items over grows the container size. By default they will be placed along axis which will overflow the container. We can control that behavior by using **flex-wrap**.

**nowrap** : Do not warp child element let them overflow the container

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row;`
    `width: 500px;`
    `/* height: 100vh; */`
    `justify-content:space-between;`
    `/* align-items: flex-end; */`
    `border: 2px black solid;`
    `flex-wrap: nowrap;`
`}`

**wrap**: It will break content in such away that element will stay inside container. It will create another unit along the main axis.If direction is row then it will create a new row and direction is column then it will create a new column

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row;`
    `width: 500px;`
    `/* height: 100vh; */`
    `justify-content:space-between;`
    `/* align-items: flex-end; */`
    `border: 2px black solid;`
    `flex-wrap: wrap;`
`}`

**wrap-reverse**: It is just like wrap but it works in reverse. So if we choose direction row then extra content will come in second row. In reverse row second row will be first and first will be second. The last item will pushed in first row and first item will be in second row.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: column;`
    `/* width: 500px; */`
    `height: 500px;`
    `/* justify-content:space-between; */`
    `/* align-items: flex-end; */`
    `border: 2px black solid;`
    `flex-wrap: wrap-reverse;`
`}`

**flex-flow** : It is combination of flex direction and flex wrap.

## Justify content along cross axis
Flexbox provide another style property for arranging content inside flexbox if content overflow the container and we use flex-wrap. When it wrap we need style to place our row/column .The style name is **align-content**. It share same value as **justify-content** and follow the same rule. The default value is stretch. If the value is stretch and flex-direction is row and flex-wrap is wrap with justify-content:flex-start;align-items: flex-start; the available height will divided and the newly created rows will be stretched along cross axis.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row;`
    `width: 500px;`
    `height: 500px;`
    `justify-content:flex-start;`
    `align-items: flex-start;`
    `border: 2px black solid;`
    `flex-wrap: wrap;`
    `align-content: stretch;`
`}`

## Re-ordering Flex-items
Inside flexbox the children element appear in order. The default is 0, no matter how many item you have they all will have order 0. The following code will change the order of second element and which make the element to appear at the end of the list. We can also specify negative value.  

`.container > div:nth-child(2){`
    `order: 2;`
`}`

In many cases it may appear that the alignment provided by justify-content is not enough, we may need to align individual item separately. We can achieve this by **align-self** style. Let us follow the example below. The container will distribute the item in two row and all item will have same height and they will star from row start but we are changing that default behavior by adding **align-self: stretch**, this will stretch only the second item till the height of second row.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row;`
    `width: 500px;`
    `height: 500px;`
    `justify-content:flex-start;`
    `align-items: flex-start;`
    `border: 2px black solid;`
    `flex-wrap: wrap;`
    `align-content: stretch;`
`}`

`.container > div:nth-child(2){`
    `order: 2;`
    `align-self: stretch;`
`}`

## Flex Grow
Let your children grow. Let us analyze the item width from the following code. Our main main container have 800px width and we have 4 items with 100px width each. This will occupy the half of our container from left to right, which means we will have 400px left in container.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `flex-direction: row;`
    `width: 800px;`
    `/* height: 500px; */`
    `justify-content:flex-start;`
    `align-items: flex-start;`
    `border: 2px black solid;`
    `/* flex-wrap: wrap; */`
    `/* align-content: stretch; */`
`}`

`.container > div {`
    `width: 100px;`
    `margin: 0px;`
`}`

Now what if we want to fill up the container with 4 items. If we change use justify-content content to distribute the width among item but that will not increase the container width itself. This is where flex grow come in. It will help us to distribute item by adjusting their width. **flex-grow** style will override the width provided initially to distribute the items. The default value for flex-grow is 0. We will keep the container style as it was, we will only change the value of **flex-grow: 1**. This will give equal width to every item. We can change the growth ration to desired value to provide our item required width 

`.container > div {`
    `width: 100px;`
    `margin: 0px;`
    `flex-grow: 1;`
`}`

Flex Shrink : The default property of flexbox is to shrink item if container width is less than total width of items. **flex-shrink** actually control that behavior. The default value is 1, which means every item will shrink equally to fit inside flexbox. Now the shrink ratio will not always match the value we have given. Before shrinking flexbox will consider the content inside the element and how much padding it has.

`.container{`
    `display: flex;`
    `/* flex-direction: row; */`
    `/* flex-direction: row-reverse; */`
    `/* flex-direction: column; */`
    `/* flex-direction: row; */`
    `flex-flow: row;`
    `width: 400px;`
    `/* height: 500px; */`
    `/* justify-content:flex-start; */`
    `/* align-items: flex-start; */`
    `border: 2px black solid;`
    `/* flex-wrap: wrap; */`
    `/* align-content: stretch; */`
`}`

`.container > div {`
    `width: 200px;`
    `margin: 0px;`
    `/* flex-grow: 1; */`
`}`

`.container div:nth-child(2){`
    `/* flex-grow: 3; */`
    `flex-shrink: 2;`
`}`

Flex basis: **flex-basis** help us to set the width or height of item based on flex-direction. Instead of using direct width/height, it is flexbox way to inform that what should be default value. In the following example flex-basis will have higher priority than width because our direction is row 

`.container > div {`
    `width: 100px;`
    `margin: 0px;`
    `flex-basis: 150px;`
    `/* flex-grow: 1; */`
`}`

flex-basis help flexbox to determine whether flexbox should grow or shrink.  

## Creating Responsive Galleries
Flexbox Grids: Creating Responsive Galleries #1 (Minimal Code)