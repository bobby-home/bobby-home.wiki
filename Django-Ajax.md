We have to send a special HTTP header containing the CSRF token.
```
'X-CSRFToken': csrf
```
Source: [stackoverflow](https://stackoverflow.com/a/6533544) and the [django documentation.](https://docs.djangoproject.com/en/3.1/ref/csrf/#setting-the-token-on-the-ajax-request)