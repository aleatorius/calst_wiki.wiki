https://www.ntnu.no/wiki/display/ntnuitubuntu/Semi-managed+Linux+servers

![image](https://user-images.githubusercontent.com/4352295/216337350-50b803cd-8496-490a-ac56-b83b47c9abbf.png)

I put 8000 port

another issue:
standard runserver will run on 127.0.0.1 and it will accept only local connection from the same pc,
to make it accessible from all sources:

`(venv) l1-l2map01:~/django_test/djangoproject$ python manage.py runserver 0.0.0.0:8000`

but in this case one needs to modify on django side settings.py:

https://stackoverflow.com/questions/57545934/you-may-need-to-add-u127-0-0-1-to-allowed-hosts


