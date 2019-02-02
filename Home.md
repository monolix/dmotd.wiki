# Welcome to the dmotd docs!

This is an informative source on how to use the package "dmotd" by Monolix.

## API
* [DMOTD](#dmotd) - _Python Object_
* **daemon** - _Module_
  * [DMOTD](#daemon-dmotd) - _Flask-inherited object_

### dmotd
This object represents the client of DMOTD.
```python
from dmotd import DMOTD
client = DMOTD("https://monolix.github.io/motd") # Define the object
print(client.raw()) # Print the raw MOTD
print(client.json()) # Print the JSON formatted MOTD
```

### daemon-dmotd
This object represents the daemon server of DMOTD. It's inherited from a [Flask](https://github.com/pallets/flask) object, so you should learn how to use its API first to use it.
```python
from dmotd.daemon import DMOTD
daemon = DMOTD("/path/to/the/motd") # Define the object - default path is "/etc/motd"
daemon.run(port=8080) # Listen on port 8080
```
Flask's web server [Werkzeug](https://github.com/pallets/werkzeug) is not **production ready**, so you should run it inside a WSGI like [Gunicorn](https://github.com/benoitc/gunicorn).
