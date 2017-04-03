Be sure to pass through the [installation](https://github.com/LLCampos/multilingual_report_annotator/wiki/Installation) process.

To run the app first you have to start a celery worker:

```
celery -A mra.celery worker --loglevel=INFO
 ```
 
Then, in another terminal window, you can run the server:

```
python manage.py runserver
```

Usually, the web app will be available at the following URL:

```
http://localhost:5000/
```

