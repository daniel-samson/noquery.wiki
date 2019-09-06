## Fetch Element(s)
```javascript
$1(selector: String, parentNode = document: baseElement): baseElement
```
returns the first element that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors.
***
```javascript
$all(selector: String, parentNode = document: baseElement): Array baseElement
```
returns an array of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors.
***

### Example
```javascript
$ready(() => {
	let navMenu = $1('.nav-menu')
	let navItems = $all('.nav-menu-items', navMenu)
	navItems.forEach((item) => $listen(item, 'mouseover', onMouseoverNavItems))
})
```


## Manage CSS classes
```javascript
$show(selector: String, parentNode = document: baseElement): undefined
```
remove the "hidden" class from all of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors.
***
```javascript
$hide(selector: String, parentNode = document: baseElement): undefined
```
add the "hidden" class from all of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors.
***
```javascript
$toggleClassName(selector: String, classNameNeedle: String, classNameReplacement: String): undefined
```
add or remove the classNameNeedle from all of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors. You can use classNameReplacement to replace the classNameNeedle with classNameReplacement.
***

### Example
```javascript
$ready(() => {
  $hide('.nav-menu-dropdown')
  $listen('.nav-menu-item', 'mouseout', () => $hide('.nav-menu-dropdown'))
  $listen('.nav-menu-item', 'mouseover', (e) => $show(e.target))
})
```

##  Handle Events
```javascript
$ready(callback: function, parentNode = document: baseElement): undefined
```
Wait for the element or document to become ready before calling the specified callback function:
***
```javascript
$stop(event: Event): undefined
```
Stop the event from further propagation of the current event in the capturing and bubbling phases, and tell the user agent that if the event does not get explicitly handled, its default action should not be taken as it normally would be
***
```javascript
$listen(selector: String, event: String, listener: function): undefined
```
Listen to the event being called from an array of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors. Call the listener (or EventTarget) when even is being called.
***
```javascript
$ignore(selector: String, event: String, listener: function, useCapture: Boolean): undefined
```
Ingore the event being called from an array of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors. Call the listener (or EventTarget) when even is being called.
***
### Example
```javascript
$ready(() => {
  $ready(() => $show('.popup') , $1('.popup')
  $listen('.image', 'resize', fixResizeImage))
  $ignore('.image', 'resize', fixResizeImage))
})
```

## Navigate
```javascript
$redirect(url: String): undefined
```
Redirect the page to a new url.
***

## Make Http Requests
```javascript
$request(method: String, url: String, send: JSON|FormData): promise
```
Make an XMLHttpRequest and return a promise when the request has been completed or errors.
***
```javascript
$get(url: String):  promise
```
Get the result from a url and return a promise when the request has been completed or errors.
***
```javascript
$post(url: String, send: JSON|FormData): promise
```
Post JSON or FormData to a url and return a promise when the request has been completed or errors.
***
```javascript
$put(url: String, send: JSON|FormData): promise
```
Make a delete request to a url with JSON or FormData to a url and return a promise when the request has been completed or errors.
***
```javascript
$delete(url: String): promise
```
Make a delete request to a url and return a promise when the request has been completed or errors.
***
```javascript
$head(url: String): promise
```
Make a hesd request to a url and return a promise when the request has been completed or errors.
*** 
```javascript
$connect(url: String): promise
```
Make a connect request to a url and return a promise when the request has been completed or errors.
***
```javascript
$trace(url: String): promise
```
Make a trace request to a url and return a promise when the request has been completed or errors.
***

# Example
```javascript
$ready(() => {
	$post("/register", new FormData(document.querySelector('form')))
	.then((xhr) => $redirect('/login/firsttime'))
	.catch((xhr) => console.error(xhr.responseText))
})
```