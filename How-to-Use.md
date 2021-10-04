# Execution

1. Go to **Terminal** and click in **New terminal**:

<a href="https://ibb.co/PZhjCvK"><img src="https://i.ibb.co/7JWCydP/terminalpython.png" alt="terminalpython" border="0"></a>

2. Write:  `py -m venv blog-mvc-django`

<a href="https://imgbb.com/"><img src="https://i.ibb.co/D7rHSwt/nuevodjango1.png" alt="nuevodjango1" border="0"></a>

**Before continuing, search for Windows Powershell and run it as administrator**.
Write: `Set-ExecutionPolicy Unrestricted`, then type "A" to Accept. It will allow running scripts:

<a href="https://ibb.co/1fWPMdp"><img src="https://i.ibb.co/DD2vY86/EJECUTAR-SCRIPTSFJANGO.png" alt="EJECUTAR-SCRIPTSFJANGO" border="0"></a>

3. Go back to VSCode terminal, go to the blog-mvc-django by writing `cd blog-mvc-django`, `cd scripts`, `.\activate`:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/8sh3RGR/nuevodjango2.png" alt="nuevodjango2" border="0"></a>

4. Go back to the root folder by writing `cd ..` twice, then type `pip install -r requirements.txt`:

<a href="https://ibb.co/j4cGzCJ"><img src="https://i.ibb.co/s30QCTW/nuevodjango3.png" alt="nuevodjango3" border="0"></a>

5. Write: `python manage.py migrate`

<a href="https://ibb.co/567wpyd"><img src="https://i.ibb.co/nbWtdvT/nuevodjango4.png" alt="nuevodjango4" border="0"></a>

6. Finally, write: `py manage.py runserver`

<a href="https://ibb.co/vYs9TNy"><img src="https://i.ibb.co/hfX04GQ/nuevodjango5.png" alt="nuevodjango5" border="0"></a>

7. Enter the following URL from a web browser:
`http://127.0.0.1:8000`

<a href="https://ibb.co/QbcxjX2"><img src="https://i.ibb.co/cgvsXxG/pagina.png" alt="pagina" border="0"></a>

# Functionalities

## Home

1. Click on **posts section**

<a href="https://ibb.co/bvH0cVM"><img src="https://i.ibb.co/QH8gyV3/home1.png" alt="home1" border="0"></a>

## Posts

1. **Posts Creation** -> Fill the form and click on **Submit**

<a href="https://ibb.co/VY06bbs"><img src="https://i.ibb.co/7txhBBq/applaravel11.png" alt="applaravel11" border="0"></a>

<a href="https://ibb.co/kGTbWx1"><img src="https://i.ibb.co/YNSnq3Z/Djangonew.png" alt="Djangonew" border="0"></a>

2. Comments Creation -> Click on Post Title and fill the form

<a href="https://imgbb.com/"><img src="https://i.ibb.co/NVjm96q/post1.png" alt="post1" border="0"></a>

<a href="https://ibb.co/KGkHZ1L"><img src="https://i.ibb.co/pP8pDmR/comment2.png" alt="comment2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/YjRxgC5/Djangonew2.png" alt="Djangonew2" border="0"></a>

_Erase the comment by clicking on **"trash"** icon._

_**Note: We're just adding a comment inside of the current post. All of this will be saved in Database**_

_Post:_

<a href="https://ibb.co/m0WvQdB"><img src="https://i.ibb.co/1MWsHBn/post.png" alt="post" border="0"></a>

_Comment:_

<a href="https://ibb.co/x2vnzDt"><img src="https://i.ibb.co/7Sc3rXd/comment.png" alt="comment" border="0"></a>

## About

1. Click on About and see the Blog's Information

<a href="https://ibb.co/mFXGfNN"><img src="https://i.ibb.co/jZWTnJJ/about.png" alt="about" border="0"></a>

## GitHub

Check other projects in our organization at GitHub by clicking on Footer's Icon

<a href="https://imgbb.com/"><img src="https://i.ibb.co/R9DPvMk/github.png" alt="github" border="0"></a>