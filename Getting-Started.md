# Requirements
* Visual Studio Code
* Python (Programming Language) and PIP (Dependencies Manager)
* Wampserver
# Installation
## Wampserver
Before to install it, you need to get first Visual C++ library: https://support.microsoft.com/es-es/topic/descargas-m%C3%A1s-recientes-compatibles-de-visual-c-2647da03-1eea-4433-9aff-95f26a218cc0, it’s recommended to install both versions:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/QvgM0KN/visual.png" alt="visual" border="0"></a>

Now download wampserver, https://www.wampserver.com/en/, and install it:

* Choose the language.
* Accept the license.
* Choose these components: PHP, MariaDB, MySQL

<a href="https://imgbb.com/"><img src="https://i.ibb.co/6bSd2Mc/val2.png" alt="val2" border="0"></a>

* Choose folder destination (Should be Local Disk C:) and now install.

* **Optional**, Change the browser: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jJR9chf/val3.png" alt="val3" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/KGfHKkT/val4.png" alt="val4" border="0"></a>


Now Start WampServer and wait for a few minutes until all services are running (green color means it):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/g4h7vHM/Imagen5.png" alt="Imagen5" border="0"></a>

_If it does not work, **restart all services** or use another program:_
Xampp -> https://www.apachefriends.org/es/download.html 

Now we need to create a database, so we need to go to http://127.0.0.1/phpmyadmin/ and write in username **“root”** and we’ll get access:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/cQWLxkH/Imagen6.png" alt="Imagen6" border="0"></a>

Then, we click in “**New**” and write the name **blog_django** and create it.

<a href="https://ibb.co/mC78NXv"><img src="https://i.ibb.co/KjHwKLN/Imagen7.png" alt="Imagen7" border="0"></a>

## Python 

Download and install python (Dependencies Manager comes included) -> https://www.python.org/downloads/, check if it’s really installed by opening **System Symbol** and writing: _**python --version**_: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/5v2VZbQ/python.png" alt="python" border="0"></a>

## Visual Studio Code

Download and install Visual Studio Code (Select your current O.S): https://code.visualstudio.com/download.

## GitHub

Download the project from GitHub -> https://github.com/MVCBlogs/blog-mvc-django/ (Download it as a .zip):

<a href="https://imgbb.com/"><img src="https://i.ibb.co/F7Vn1tV/Imagen3.png" alt="Imagen3" border="0"></a>

Open Visual Studio and open the project folder (Once you have unzipped it), on left side should look like this:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/RB7s62j/left.png" alt="left" border="0"></a>

# Execution

Now go to “**Terminal**” and click in “**New terminal**”:

<a href="https://ibb.co/PZhjCvK"><img src="https://i.ibb.co/7JWCydP/terminalpython.png" alt="terminalpython" border="0"></a>

Now write **_pip install django-bootstrap-v5_**:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/GPJY9YG/pip-bootstrap.png" alt="pip-bootstrap" border="0"></a>

Next, write **_python manage.py migrate_**:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/PCMgnsD/migrate.png" alt="migrate" border="0"></a>

Finally, write _**py manage.py runserver**_ to run the application and copy that URL on your browser:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/wyM8bCM/runserver.png" alt="runserver" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/z8yxV74/runserer-resultado.png" alt="runserer-resultado" border="0"></a>

<a href="https://ibb.co/QbcxjX2"><img src="https://i.ibb.co/cgvsXxG/pagina.png" alt="pagina" border="0"></a>
