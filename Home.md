The only required argument:

-   `target` **([String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function))** URL or Function to send edited content to

Full list of options:

-   `options` **[Object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object)?** Additional options
    -   `options.ajaxoptions` **[Object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object)?** jQuery Ajax options. See <https://api.jquery.com/jQuery.ajax/>
    -   `options.before` **[Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function)?** Function to be executed before going into edit mode
    -   `options.callback` **[Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function)?** Function to run after submitting edited content
    -   `options.cancel` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** Cancel button value, empty means no button
    -   `options.cols` **[Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)?** Number of columns if using textarea
    -   `options.cssclass` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** CSS class to apply to input form; use 'inherit' to copy from parent
    -   `options.data` **([String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function))?** Content loaded in the form
    -   `options.event` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** jQuery event such as 'click' of 'dblclick'. See <https://api.jquery.com/category/events/> (optional, default `'click'`)
    -   `options.height` **([String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number))** Height of the element in pixels or 'auto' or 'none' (optional, default `'auto'`)
    -   `options.id` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** POST parameter name of edited div id (optional, default `'id'`)
    -   `options.indicator` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** Indicator html to show when saving
    -   `options.label` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** Label for the form
    -   `options.loaddata` **([String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function))?** Extra parameters to pass when fetching content before editing
    -   `options.loadtext` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** Text to display while loading external content (optional, default `'Loadingâ€¦'`)
    -   `options.loadtype` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** Request type for load url (GET or POST) (optional, default `'GET'`)
    -   `options.loadurl` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** URL to fetch input content before editing
    -   `options.maxlength` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** The maximum number of character in the text field
    -   `options.method` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** Method to use to send edited content (POST or PUT)
    -   `options.name` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** POST parameter name of edited content (optional, default `'value'`)
    -   `options.onblur` **([String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function))** Use 'cancel', 'submit' or function (optional, default `'cancel'`)
    -   `options.onerror` **[Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function)?** function(settings, original, xhr) { ... } called on error
    -   `options.onreset` **[Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function)?** function(settings, original) { ... } called before reset
    -   `options.onsubmit` **[Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function)?** function(settings, original) { ... } called before submit
    -   `options.placeholder` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** Placeholder text or html to insert when element is empty (optional, default `'Click to edit'`)
    -   `options.rows` **[Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number)?** number of rows if using textarea
    -   `options.select` **[Boolean](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean)?** When true text is selected
    -   `options.showfn` **[Function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function)?** Function that can animate the element when switching to edit mode
    -   `options.size` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** The size of the text field
    -   `options.style` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** Style to apply to input form; 'inherit' to copy from parent
    -   `options.submit` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** submit button value, empty means no button
    -   `options.submitdata` **[Object](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object)?** Extra parameters to send when submitting edited content
    -   `options.tooltip` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)?** Tooltip text that appears on hover (via title attribute)
    -   `options.type` **[String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String)** text, textarea or select (or any 3rd party input type) (optional, default `'text'`)
    -   `options.width` **([String](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String) \| [Number](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number))** The width of the element in pixels or 'auto' or 'none' (optional, default `'auto'`)
