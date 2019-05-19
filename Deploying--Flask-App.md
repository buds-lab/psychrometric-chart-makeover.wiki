Created Application Using Flask
http://flask.pocoo.org/docs/1.0/quickstart/#static-files

Deployed Using Elastic Beanstalk following the following guide
https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-flask.html

However, I had to use this guide regarding the credentials 
https://medium.com/@rodkey/deploying-a-flask-application-on-aws-a72daba6bb80

## Problems Encountered

1) application, not app

In the flask tutorial, you use 
```python
#Define flask name
app = Flask(__name__)

#Load Base version of the graph with default values
@app.route('/')
def graphs():
    #Code goes here
```
Howver `app` must be changed to `application` for the WSGI deployment, and the file must be called `application.py` http://blog.uptill3.com/2012/08/25/python-on-elastic-beanstalk.html
```python
#Define flask name
application = Flask(__name__)

#Load Base version of the graph with default values
@application.route('/')
def graphs():
    #Code goes here
```

2) Latex
The code uses latex but latex is not installed on server

3) `.ebextensions`

Added an `.ebextensions` directory with a file `pj-psychro.config` according to the following response https://stackoverflow.com/questions/41812497/aws-elastic-beanstalk-script-timed-out-before-returning-headers-application-p

```
files:
  "/etc/httpd/conf.d/wsgi_custom.conf":
    mode: "000644"
    owner: root
    group: root
    content: |
      WSGIApplicationGroup %{GLOBAL}
```
