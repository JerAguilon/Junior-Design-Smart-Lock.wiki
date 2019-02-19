# Creating a Lock

Before the lock can make requests to the server, we first need to register the lock with the DB. As an admin, make a POST request to `/api/v1/admin/locks` with a secret key.

*How do I make myself an admin?* For now, just hack it out like so:

1. Go to the firebase console for the Junior Design project
2. Go to the `Database` pane and select `Realtime Database`
3. Under the `Users` document, find your user id. Manually add a key/value pair of `isAdmin: true`.

Python code snippet

```
# Run this on whatever device you want, like your laptop
# All this snippet does is create a lock on the DB. You will
# then transfer the secret and lock id to the lock device in some
# file.

import pyrebase
import requests

# replace the following with the appropriate values
config = {
    "apiKey": firebase_variables['apiKey'],
    "authDomain": firebase_variables['authDomain'],
    "databaseURL": firebase_variables['databaseURL'],
    "storageBucket": firebase_variables['storageBucket'],
    "serviceAccount": firebase_variables['serviceAccount'],
}

app = pyrebase.initialize_app(config)
auth = app.auth()

user = auth.sign_in_with_email_and_password("username@email.com", "password")
id_token = user['idToken']

response = requests.post(
    'url_for_app.com/api/v1/admin/locks',
    headers={
        'Authorization': id_token,
    },
    json={
        'secret': 'password1234',
    }
)
print(response.get_json())
# Returns something like { 'id': 'my_id', otherargshere }
```

# Updating a lock

Notice that we set the secret to password1234 and it returned the ID of the lock. These values will be saved as a file on the raspberry pie so that the device can access it. Then, you can interact with the endpoints in the snippet below.

### Changing a lock status
```
# from the hardware device
import requests


# Optimally, this SHOULD NOT be stored in source code. Keep it in a
# .ini file and read from it, or use command line arguments.
LOCK_ID = "-LJodsifo_jfaowijfexample"
SECRET = "password1234"

# Base 64 encode the lock id and secret
user_pass = base64.b64encode(
    "{}:{}".format(LOCK_ID, SECRET).encode()).decode('ascii')
response = client.put(
    '/api/v1/hardware/status',
    json={
        'status': "OPEN",
    },
    headers={
        'Authorization': 'Basic ' + user_pass,
    },
)
print(response.get_json())
# Looks like {"status": "OPEN"}
```

### Getting a lock status
```
# from the hardware device
import requests

LOCK_ID = "-LJodsifo_jfaowijfexample"
SECRET = "password1234"

# Base 64 encode the lock id and secret
user_pass = base64.b64encode(
    "{}:{}".format(LOCK_ID, SECRET).encode()).decode('ascii')
response = client.get(
    '/api/v1/hardware/status',
    headers={
        'Authorization': 'Basic ' + user_pass,
    },
)
print(response.get_json())
# Looks like {"status": "OPEN"}
```