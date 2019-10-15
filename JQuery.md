When selected one or more element with jQuery, a jQuery object is returned. If a selector returns one element, jQuery contains a reference to just one element node. If a selector returns several elements, the object contains references to each element:
$('ul')--jQuery object contains a reference to just one <ul>
$('li')-- jQuery object has references for each <'li'>

Some helpful methods:
* .html()--retrieves only the HTML inside the first element in the matched set with descendants. When used to update, gives every element the same new content.

* .text()--returns the content from every element in the selection along with the text from descendants. When used for update, gives every element the same new text content.

* .before()--inserts content _before_ the selected element

* .after()--inserts content _after_ the selected element

* .prepend()--inserts content _inside_ the selected element after the opening tag

* .append()--inserts content inside the selected element before the closing tag


