Welcome to the noquery wiki!


```javascript
$ready(callback: function, parentNode = document: baseElement): undefined
```
wait for the element or document to become ready before calling the specified callback function.


```javascript
$1(selector: String, parentNode = document: baseElement): baseElement
```
returns the first element that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors.


```javascript
$all(selector: String, parentNode = document: baseElement): Array baseElement
```
returns an array of elements that is a descendant of the baseElement on which it is invoked that matches the specified group of selectors.


```javascript
$show(selector: String, parentNode = document: baseElement): undefined
```
```javascript
$hide(selector: String, parentNode = document: baseElement): undefined
```
```javascript
$toggleClassName(selector: String, classNameNeedle: String, classNameReplacement: String): undefined
```
```javascript
$stop(event: Event): undefined
```
```javascript
$listen(selector: String, event: String, listener: function): undefined
```
```javascript
$ignore(selector: String, event: String, listener: function, useCapture: Boolean): undefined
```
```javascript
$redirect(url: String): undefined
```
```javascript
$request(method: String, url: String, send: JSON|FormData): promise
```
```javascript
$get(url: String):  promise
```
```javascript
$post(url: String, send: JSON|FormData): promise
```
```javascript
$put(url: String, send: JSON|FormData): promise
```
```javascript
$delete(url: String): promise
```
```javascript
$head(url: String): promise
```
```javascript
$connect(url: String): promise
```
```javascript
$trace(url: String): promise
```