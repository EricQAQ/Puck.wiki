If you want to build a hello world app and return a json object, you can do it like this:

```python
from puck import Puck, api_response, request

app = Puck()

@app.route('/', methods=['GET'])
def hello():
    return api_response(
        data={
            'test': 'hello world!'
        }
    )

if __name__ == '__main__':
    app.run()
```
If you just want return a string, like this:

```python
from puck import Puck

app = Puck()

@app.route('/', methods=['GET'])
def hello():
    return 'hello world!'

if __name__ == '__main__':
    app.run()
```