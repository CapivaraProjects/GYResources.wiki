We need to install some dependences if you want to run locally, starting by PostgreSQL and python libraries:

```zsh
sudo apt update && \
  sudo apt install postgresql \
    python3-dev
    python3-pip
```

edit `/etc/postgresql/9.5/main/pg_hba.conf` changing this line:

```
local   all             postgres                                     peer
```

to:

```
local   all             postgres                                     trust
```

and restart postgresql services:

```zsh
sudo /etc/init.d/postgresql restart
```
Now you can execute postgres commands, create the capivara user, set password and define database:

```
createuser -d -s -U postgres -e capivara
psql -U postgres -c "ALTER USER capivara WITH PASSWORD 'test';"
psql -U postgres -c "CREATE DATABASE green_eyes;"
```

Add the following line to `/etc/postgresql/9.5/main/pg_hba.conf` and restart postgresql again:
```
local   all             capivara                                     md5
```

Feed the database:
```zsh
psql green_eyes -U capivara < backupGreeneyes.sql
```
clone the repository and install dependences:
```zsh

git clone https://github.com/CapivaraProjects/GYResources.git
cd GYResources
pip3 install -r requirements.txt
export PYTHONPATH=$PYTHONPATH:$(pwd)
```

Now you can contribute to this project!
