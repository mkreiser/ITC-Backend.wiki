Welcome to the backend of the ITC website. This backend manages the records and performances, as well as hosting content for the site's front end.

## Dependencies
The backend uses Python `3.5.2` and Django `1.9.7`. All other dependencies are listed in `requirements.txt` and can be installed using `pip install -r requirements.txt`. 

## CLI Commands
Run all of these commands from the root directory where `manage.py` lives.

* `python manage.py runserver` - Run the server locally
* `python manage.py makemigrations` - Update the database with new changes to the models
* `python manage.py migrate` - Applies migrations

`makemigrations` then `migrate` should be ran after changes to `models.py` to apply changes to the database.

## Understanding the files
### admin.py
Management for the admin panel. Nothing needs to be in here.

### apps.py
Names the app. This should never be changed.

### models.py
This is where each model is defined. Each model represents a SQL table. The properties of each model are defined using the django `models` fields. 

* `CharField` represents a text field (a `max_length` must be defined`). `choices` can restrict the possible options to a multiple choice style field.
* `BooleanField` represents a `true`/`false` field
* `DateField` represents a date
* `TextField` represents an unlimited text field.
* `ForeignKey` represents another model. If you want to reference an `Athlete` from a `Result`, use a `ForeignKey`. `on_delete` describes what happens to the current model when the model referenced by the `ForeignKey` is deleted. In order to best preserve records, this should default to `models.DO_NOTHING`.

When Python prints an object (using `print()`), Python prints the memory reference to the object, not the object itself. Defining a `__str__` method returns what Python will print for the model instead of the memory reference.
