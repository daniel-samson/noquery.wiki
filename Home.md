Welcome to the noquery wiki!


```javascript
$ready(callback: function, parentNode: baseElement): undefined
```
```javascript
$1(selector: String, parentNode): baseElement
```
```javascript
$all(selector: String, parentNode: baseElement): baseElement[]
```
```javascript
$show(selector: String, parentNode: baseElement): undefined
```
```javascript
$hide(selector: String, parentNode: baseElement): undefined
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