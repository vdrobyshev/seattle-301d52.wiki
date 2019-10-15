Responsive web design generally means to react quickly and positively to any change, while adaptive web design means to be easily modified for a new purpose or situation, such as change. Mobile web design means to build a separate website commonly on a new domain solely for mobile users.

Responsive design has 3 main components: _flexible layouts_ (with a flexible grid, capable of dynamically resizing to any width), _media queries_ (provide the ability to specify different styles for individual browser and device circumstances), and _flexible media_ (images, videos, and other media types need to be scalable, changing their size as the size of the viewport changes).

Flexible layouts use formula: **target ÷ context = result**
Media queries use the @media rule ex: @media all and (max-width: 1024px) {...}. Common media types include all, screen, print, tv, and braille.

For mobile devices, use the minimum-scale, maximum-scale, initial-scale (numbers between 1 and 10), and user-scalable properties.

One quick way to make media scalable is by using the max-width property with a value of 100%. 

To get embedded media to be fully responsive, the embedded element needs to be absolutely positioned within a parent element. The parent element needs to have a width of 100% so that it may scale based on the width of the viewport. The parent element needs to have a height of 0.


