##1.  Code comments 
### gorrilla-bot.py

```python
import requests 
```
Importing module to send HTTP/1.1 requests and access the response data.

```python
with open('.token', 'r') as f:
        token = f.read().rstrip()
    url = 'https://api.telegram.org/bot{}/'.format(token)
```
Opening and reading .token file. The rstrip method is included to remove right whitespace characters(line break for UNIX files, carriage return and line break for Windows files) to keep only token value.
The format method is used to do complex variable substitutions and value formatting, it substitutes replacement field ({}) with the string token.



