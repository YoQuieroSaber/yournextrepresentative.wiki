If you're not using vagrant in production and you need to get all the pre-requisites installed for YourNextMP in a newly configured VPS, these are the commands you should run:

Environment installation

`sudo apt-get update`

`sudo apt-get install git python-pip postgresql-server-dev-all  postgresql libffi-dev python-dev libffi-dev libssl-dev libxml2-dev libxslt1-dev ruby`

`sudo gem install sass -v 3.2.19`

`mkdir ynr-venv`

`cd ynr-venv`

`mkvirtualenv --python=/usr/bin/python2.7 ynr-venv`

`setvirtualenvproject`

`git clone https://github.com/yoquierosaber/yournextrepresentative.git`

`git submodule update --init`

Copy the example configuration file to conf/general.yml:
`cp yournextrepresentative/conf/general.yml-example yournextrepresentative/conf/general.yml`

Edit yournextrepresentative/conf/general.yml to fill in details of the PopIt instance you're using.

`cd yournextrepresentative`

`pip install -r requirements.txt`

`python manage.py migrate`

`python manage.py createsuperuser`


# Configure Popit
http://popit.poplus.org/docs/install/

Create a user
Create a new instance
Get your API key

Change general.yml to point to your instance and API key

# Initialize ynr
Optionally, regenerate your messages (needed for new translations)
`./manage.py compilemessages`

If there's any error in css or missing images, try this:
`./manage.py collectstatic`

Fill information
` ./manage.py ar_elections_2015_create_popit_organizations`
` ./manage.py ar_elections_2015_create_popit_posts`
` ./manage.py ar_elections_2015_import_candidates_csv`

` ./manage.py cached_counts_create`

# Run the ynr server
`./manage.py runserver`

Access: http://localhost:8000
