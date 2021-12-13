# Harmony
[Harmony](https://harmony-io.herokuapp.com/) is a Discord clone developed by a small group of App Academy students. 

## Getting started

1. Clone this repository (only this branch)

   ```bash
   https://github.com/nummyrice/Harmony-discord-clone.git
   ```

2. Install dependencies

      ```bash
      pipenv install --dev -r dev-requirements.txt && pipenv install -r requirements.txt
      ```

3. Create a **.env** file based on the example with proper settings for your
   development environment
4. Setup your PostgreSQL user, password and database and make sure it matches your **.env** file

5. Get into your pipenv, migrate your database, seed your database, and run your flask app

   ```bash
   pipenv shell
   ```

   ```bash
   flask db upgrade
   ```

   ```bash
   flask seed all
   ```

   ```bash
   flask run
   ```

6. Now let's get your front end up and running; you will need a separate terminal to run the frontend react-redux web app
   ```bash
   cd ./react-app
   ```
   ```bash
   npm install
   ```
7. Once dependancies are installed, run the app
   ```bash
   npm start
   ```
8. navigate to localhost in your web browser to start using Harmony-io

## Using the App

* From the landing page you can create an account or simply use our "Demo User" feature to login instantly

* Once logged in you can create a new Server using the plus button to the left

* With your own server created, you can now add channels using the second column from the left

* To invite other logged in users to your server, use the options in the center column to produce a url link. Share this with registered users and they will be joined to the server upon visiting the web address.

* Select a channel to begin messaging.

## Tech Stack 


* Javascript

* React JS

* Redux

* Python

* SQL Alchemy

* Alembic

* Faker API

* SocketIO

* BOTO3/Core AWS upload

## Featured Code

* We used AWS for image upload. Python's boto3 allows us to accomplish this seemlessly.
```python
@server_routes.route('/', methods=['POST'])
@login_required
def new_server():
    print('in route')
    form = NewServerForm()
    url = "strings"
    print(form.data["private"])
    if not form.data["private"]:
        form['csrf_token'].data = request.cookies['csrf_token']
        if "image_url" not in form.data:
            return {"errors": "image required"}, 400

        image = form.data["image_url"]

        # if not allowed_file(image.filename):
        #     return {"errors": "file type not permitted"}, 400

        image.filename = get_unique_filename(image.filename)

        upload = upload_file_to_s3(image)

        if "url" not in upload:
            return upload, 400

        url = upload["url"]

    if form.data["name"]:
        print('request files', form.data)
        server = Server(
            name=form.data['name'],
            image_url=url,
            private=form.data['private'],
            owner_id=current_user.id
        )
        db.session.add(server)
        db.session.commit()
        member = Member(
            user_id=current_user.id,
            server_id=server.to_dict()['id']
        )
        db.session.add(member)
        db.session.commit()
        handle_add_channel(server.to_dict())
        return server.to_dict()
    return {'errors': validation_errors_to_error_messages(form.errors)}, 400

```

* Harmony-io also utilizes webSockets for LiveChat

```python
from flask_socketio import SocketIO

socketio = SocketIO(cors_allowed_origins="*")


def handle_add_server(data):
    socketio.emit("add_server", data, broadcast=True)


def handle_edit_server(data):
    socketio.emit("edit_server", data, broadcast=True)


def handle_delete_server(data):
    socketio.emit("delete_server", data, broadcast=True)


def handle_add_channel(data):
    socketio.emit("add_channel", data, broadcast=True)


def handle_edit_channel(data):
    socketio.emit("edit_channel", data, broadcast=True)


def handle_delete_channel(data):
    socketio.emit("delete_channel", data, broadcast=True)


def handle_add_message(data, server_id):
    print(server_id)
    socketio.emit("add_message", {"data": data,
                  "server_id": server_id}, broadcast=True)


def handle_edit_message(data, server_id):
    socketio.emit("edit_message", {"data": data,
                  "server_id": server_id}, broadcast=True)


def handle_delete_message(data, server_id):
    socketio.emit("delete_message", {"data": data,
                  "server_id": server_id}, broadcast=True)
```