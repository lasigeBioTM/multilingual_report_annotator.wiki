### Check your dependencies.

List of dependencies [here](https://github.com/LLCampos/multilingual_report_annotator/wiki/Configuration-file).

### Create database in MySQL

I called mine "mra".

### Clone repository

```
git clone git@github.com:LLCampos/multilingual_report_annotator.git
```

### Create Python virtual environment 

Optional but recommended. I use [this](http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/).

### Install Python requirements

```
cd multilingual_report_annotator
pip install -r requirements.txt
```

### Create configuration file

Instructions [here](https://github.com/LLCampos/multilingual_report_annotator/wiki/Configuration-file).

### Setup Tables

```
python manage.py db upgrade
python manage.py db migrate 
```


