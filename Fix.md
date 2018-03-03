Such a simple site like this doesn't need jQuery at all. Without jQuery, we reduce the [attack surface](https://en.wikipedia.org/wiki/Attack_surface) of our web page.

[HTML5 security policy](https://www.w3.org/TR/2008/WD-html5-20080610/dom.html#innerhtml0) actually prevents interpretation of scripts that are injected with `innerHTML`. Nevertheless, it would be safer to use `innerText` instead.

```javascript
document.getElementById('note').innerText = note; 
```