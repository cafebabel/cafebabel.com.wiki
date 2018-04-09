## Users (1 minute)

```
ssh prod@91.194.60.65
cd ~/cafebabel && source ~/ve/bin/activate
./manage.py dumpdata --settings=settings.prod users.User > users.json
```

And then:

```
ssh preprod@preprod.cafebabel.fr
rsync -az prod@91.194.60.65:~/cafebabel/users.json .
```

## Articles (30 minutes)

```
ssh prod@91.194.60.65
cd ~/cafebabel/bin && source ~/ve/bin/activate
python export_articles.py --limit=35000 --settings=settings.prod > ~/tmp/articles35000.json
python export_articles.py --settings=settings.prod --start=35000 --limit=70000 > ~/tmp/articles35000-70000.json
```

And then:

```
ssh preprod@preprod.cafebabel.fr
rsync -az prod@91.194.60.65:~/tmp/articles35000.json .
rsync -az prod@91.194.60.65:~/tmp/articles35000-70000.json .
```

## Loading users and articles (about 45 minutes)

### Preprod

```
ssh preprod@preprod.cafebabel.com
cd ~/cafebabel.com && source ./venv/bin/activate
FLASK_APP=preprod.py flask initdb
FLASK_APP=preprod.py flask load_migrations --users-filepath=../users.json --articles-filepath=../articles35000.json --articles-filepath2=../articles35000-70000.json
```

### ⚠️ PROD!

```
ssh prod@cafebabel.com
cd ~/cafebabel.com && source ./venv/bin/activate
FLASK_APP=prod.py flask initdb
FLASK_APP=prod.py flask load_migrations --users-filepath=../users.json --articles-filepath=../articles35000.json --articles-filepath2=../articles35000-70000.json
```