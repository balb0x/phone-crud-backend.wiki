The database is configured using 3 kind of data models:

### User Model

```
class User(BaseDocument):
    """
    Class to store the user information.
    """
    public_id = db.StringField()
    username = db.StringField()
    password = db.StringField()
    is_admin = db.BoolField()
```

Stores the following data:

- public_id -> Public identifier which makes the user trackeable by the client
- username -> Username of the user, used for the login process  
- password -> Password of the accout, used for the login process  
- is_admin -> Whether or not the user has admin privileges


### Brand Model

```
class Brand(BaseDocument):
    """
    Class to store the brand information.
    """
    name = db.StringField()
    country = db.StringField()
    year = db.IntField()
    ceo = db.StringField()
    entry = db.IntField()
    isin = db.StringField()
``` 

Stores the following data:
- name -> Name of the brand
- country -> Foundation country of the brand
- year -> Foundation year of the brand
- ceo -> Current CEO
- entry -> Current brand income in $
- isin -> International Securities Identification Numbering system


### Phone Model

```
class Phone(BaseDocument):
    """
    Class to store the phone information.
    """
    name = db.StringField()
    brand = db.DocumentField(Brand)
    so = db.StringField()
    water_proof = db.BoolField()
    h5g = db.BoolField()
    ram = db.IntField()
```

Stores the following data:
- name -> Name of the Phone
- brand -> Brand referencing the brand resource
- so -> Operative System
- water_proof -> Whether the phone is water resistant or not
- h5g -> Whether the phone has 5G Connectivity support
- ram -> Amount of ram in GB

### Common information

All the models extend the `BaseDocument` class which, at the same time, extends the `db.Document` class from the `MongoAlchemy` classes. 

The intention of `BaseDocument` class is to simplyfy the JSON exporting process during the API calls