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

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row-reverse;
    /* height: 100vh; */
    justify-content: flex-start;
}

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

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: column-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content: center;
}

**space-around**: This will put space around the element so that element can spread throughout the axis based on direction. It will keep same space to both left and right of the container.

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: column-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content: space-around;
}

**space-between**: It is almost same like space-around but space-between does not keep space to the both end.

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: column-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content: space-between;
}  

## Align Items along cross axis 
The cross axis is the axis opposite to the flex direction. If we choose row or row-reverse then cross axis will be the Y axis.

**stretch** : This means item will spread all over the cross axis. this default value

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content:space-between;
    align-items: stretch;
} 

**flex-start** : Item will move towards start of cross axis

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content:space-between;
    align-items: flex-start;
}

**flex-end**: Items will move toward end of cross axis

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content:space-between;
    align-items: flex-end;
}

**center**: Item will be placed along the center of cross axis.

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content:space-between;
    align-items: center;
}

**baseline**: Align items according to the flexbox item's baseline. A common example is flexitem with different font size, in that case item will be aligned in such a way that the baseline of all elements will be in same line.

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row-reverse;
    /* width: 100%; */
    height: 100vh;
    justify-content:space-between;
    align-items: baseline;
}

## Multiple rows and wrapping inside flex container
What will happen if our items over grows the container size. By default they will be placed along axis which will overflow the container. We can control that behavior by using **flex-wrap**.

**nowrap** : Do not warp child element let them overflow the container
.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row;
    width: 500px;
    /* height: 100vh; */
    justify-content:space-between;
    /* align-items: flex-end; */
    border: 2px black solid;
    flex-wrap: nowrap;
}

**wrap**: It will break content in such away that element will stay inside container. It will create another unit along the main axis.If direction is row then it will create a new row and direction is column then it will create a new column

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: row;
    width: 500px;
    /* height: 100vh; */
    justify-content:space-between;
    /* align-items: flex-end; */
    border: 2px black solid;
    flex-wrap: wrap;
}

**wrap-reverse**: It is just like wrap but it works in reverse. So if we choose direction row then extra content will come in second row. In reverse row second row will be first and first will be second. The last item will pushed in first row and first item will be in second row.

.container{
    display: flex;
    /* flex-direction: row; */
    /* flex-direction: row-reverse; */
    /* flex-direction: column; */
    flex-direction: column;
    /* width: 500px; */
    height: 500px;
    /* justify-content:space-between; */
    /* align-items: flex-end; */
    border: 2px black solid;
    flex-wrap: wrap-reverse;
}