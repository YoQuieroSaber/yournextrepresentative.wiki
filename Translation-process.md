Note: by the time an actual human reads this, this should be unnecesary, but I'm documenting the process here.

To translate mark strings with the `{%trans "string" %}` tag or the `{%blocktrans} string '{{var}}' {%endblocktrans}` formats in HTML or the `_("string")` in Python.

Then run 
    django-admin.py makemessages -l es_AR

Where es-AR is the language you're trying to create a locale for.

Make sure all the files have a recognizable encoding in the header or you will get errors. To fix errors recursively with the latin-1 encoding, you can use this line (at your own risk)
    find . -name "*.py" -print | xargs sed -i.bak s/latin\-1/ISO\-8859\-1/

One you run the makemessages, you will find a file named locale/es_AR/django.po and you can start adding translated strings in that file there.

