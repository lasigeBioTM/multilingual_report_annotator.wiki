This page will explain how to create and fill the mandatory configuration file. 
First, create the file.

```
cp config_template.cfg config.cfg
```

Ok, now let's go step by step.

### SQLALCHEMY_DATABASE_URI

URL to your database. It will something like this:

```
SQLALCHEMY_DATABASE_URI = 'mysql+pymysql://{username}:{password}@{host}/{database_name}'
```

An example:

```
SQLALCHEMY_DATABASE_URI = 'mysql+pymysql://lcampos:unicornsarepretty@localhost/mra'
```

### DEBUG 

From what I understand this should be True in development environments (on your local machine) but False in production (on a server, with real users).

### UNBABEL_USERNAME & UNBABEL_API_KEY

If you're working on this, maybe you're probably in contact with someone from Unbabel or Faculty of Sciences. Ask around to see if you can get a username and API Key. However, if you're going to use other translation service, this is not going to be needed. 

### BIOPORTAL_API_KEY ###

You can get this after creating an account in their [website](http://bioportal.bioontology.org/). 

### ROOT_URL

This parameter is used to create a callback URL that Unbabel uses to send back a translation. If the app is on a live server, this is going to just be the root URL of the app. If you're working on a local machine and using Unbabel, you'll need to use something like ngrok. Run:

```
ngrok http 5000
```

5000 is the port that Flask normally uses. 

Copy the "Forwarding" value and it to the config file. In my case:

```
ROOT_URL = 'https://fc34861c.ngrok.io'
```

### CELERY_BROKER_URL

This is going to depend on the broker [you are using](http://docs.celeryproject.org/en/latest/getting-started/brokers/). In my case, that I'm using RabbitMQ:

```
CELERY_BROKER_URL = 'amqp://'
```





