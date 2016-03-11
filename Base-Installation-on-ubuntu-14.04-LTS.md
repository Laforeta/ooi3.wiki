Install dependent system packages

    apt-get update
    apt-get upgrade
    apt-get install git supervisor python3-pip python3.4-venv libffi-dev libssl-dev

Clone source repository

    cd /srv
    git clone https://github.com/acgx/ooi3.git

Set up a python 3.4 virtualenv in the cloned repo and install required packages automatically

    pyvenv-3.4 ooi3
    cd ooi3
    source bin/activate
    pip install -U pip setuptools
    pip install -r requirements.txt
    deactivate

Add the following program group to your current supervisor configuration or ad a standalone .conf file under /etc/supervisor/conf.d/

    [program:ooi3]
    command=/srv/ooi3/bin/python3.4 /srv/ooi3/ooi.py
    environment=OOI_SECRET_KEY="$32-bit_alphaneumeric_string$"
    directory=/srv/ooi3
    autostart=true
    autorestart=true
    user=www-data

Note: OOI3 listens on 127.0.0.1:9999 by default. This behavior can be changed by running ooi using the -H and -p argument, e.g.

    command=/srv/ooi3/bin/python3.4 /srv/ooi3/ooi.py -H 127.0.0.2 -p 8080