Welcome to the BootStrap-Flexbox-Demo wiki!

# What is Flexbox?
CSS Flexible Box Module-> one-dimensional layout model

* flexible and efficient layouts
* distribute space among items 
* control their alignment

## Layout modes
* Block, for sections in a webpage
* Inline, for text
* Table, for two-dimensional table data
* Positioned, for the explicit position of an element
# Why Flexbox?
* a lot of flexibility
* arrange items
* spacing
* alignment
* order of items
* bootstrap 4 is built on top of the flex layout

## Terminology
* Flex Container
* Flex Items
### Flexbox axes
* Main Axis
( Horizontale -> Main start -  Main size - Main end)
* Cross Axis
 ( Vertical -> Cross start - Cross size - Cross end)
# Flex Container Properties
* display
* flex-direction
* flex-wrap
* flex-flow
* justify-content
* align-items
* align-content
## display
   Create either a block level or inline level flex container.
* flex
* inline-flex
* block
* inline-block
* none
### flex-direction
    Sets the direction of main axis.
* row
* row-reverse
* column
* column-reverse
### flex-wrap  
     Control the wrapping of flex items within the container.
* nowrap
* wrap
* wrap-reverse
### flex-flow
      Shorthand for flex direction and flex wrap.
* flex-flow:  flex-direction flex-wrap
* flex-flow: row-reverse wrap-reverse;
### justify-content
        Align items and distribute any extra spacing in the parent container.
        The alignment is always along the main axis.
* flex-start
* flex-end
* center
* space-between
* space-around
* space-evenly
### align-items
    Align items along the cross axis.
* flex-start
* flex-end
* center
* baseline
* stretch
### align-content
    Aligns lines of content along the cross axis and distribute any extra
    spacing in the parent container.
* flex-start
* flex-end
* center
* space-between
* space-around
* stretch
# Flex item properties
* order
* flex-grow
* flex-shrink
* flex-basis
* flex
* align-self
## order
   Control the order of items in the flex container.the 
   Integer value 
### flex-grow  
    Dictates what amount of the available space inside the flex container the item should take up.
    Relative to the other items in the container.
    Default value is 0 - items do not grow.
    flex-grow value of 1 - flex items grow evenly.
### flex-shrink
     Dictates the shrink factor of the flex items when the default size of flex items is larger than the flex 
     container.
     Relative to the other items in the container.
     Default value is 1.
### flex-basis
    Set the initail size of a flex item.
    Pixels, percentages or relative units.
    Default value is auto.
### flex
    Short hand for flex grow, flex shrink and flex basis.
* flex: flex-grow flex-shrink flex-basis
* flex: 2 5 200px;
### align-self
    Align the items individually.
    Values like auto, flex-start, flex-end, center and stretch.
    Overrides the align-items value of the flex container.
### Referal Link
https://getbootstrap.com/docs/4.4/layout/grid/
https://getbootstrap.com/docs/4.4/components
https://getbootstrap.com/docs/4.4/utilities/flex/
https://github.com/angular/flex-layout/wiki/Responsive-API
https://flexboxfroggy.com/