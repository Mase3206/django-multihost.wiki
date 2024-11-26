### Static files aren't being served

Make sure your 'requirements.txt' file has Whitenoise version 6.8.x in it. Example:

```
# requirements.txt
whitenoise~=6.8
```