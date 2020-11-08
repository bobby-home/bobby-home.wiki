We have to send a special HTTP header containing the CSRF token.
```
'X-CSRFToken': csrf
```
Source: [stackoverflow](https://stackoverflow.com/a/6533544). I didn't find any django documentation about this.