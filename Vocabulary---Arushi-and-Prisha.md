# Vocabulary

## Binary
Usage of digits 1s and 0s to store data.

ex: The binary number 1010 is 10 in decimal

## Hexadecimal
Base 16 system used to simplify representation of binary

![Hexadecimal](https://github.com/arushi10/codefish/blob/main/static/assets/hexadecimal.png)

`document.getElementById('hexadecimal').innerHTML = parseInt(binary, 2).toString(16);`

## Bit
Binary Digit - Smallest increment of data on a computer

![Bit](https://github.com/arushi10/codefish/blob/main/static/assets/bit.png)

## Nibble
4 bits

![Nibble](https://github.com/arushi10/codefish/blob/main/static/assets/nibble.png)

## Byte
8 bits -> basic unit of computer storage and processing

![Byte](https://github.com/arushi10/codefish/blob/main/static/assets/nibble.png)

## Data
Information taken from a program or function

## Metadata
Data describing data. 
ex. 
`img_list = [
            {'source': "Peter Carolin", 'label': "Lassen Volcano", 'file': "lassen-volcano-256.jpg"},
            {'source': "iconsdb.com", 'label': "Black square", 'file': "black-square-16.png"},
            {'source': "iconsdb.com", 'label': "Red square", 'file': "red-square-16.png"},
            {'source': "iconsdb.com", 'label': "Green square", 'file': "green-square-16.png"},
            {'source': "iconsdb.com", 'label': "Blue square", 'file': "blue-square-16.jpg"},
            {'source': "iconsdb.com", 'label': "White square", 'file': "white-square-16.png"},
        ]`

[RGB](https://github.com/VidhiKulkarni/codefish/tree/main/templates/rgb)


## Data Abstraction
Reduction of complexity that focuses on main idea.

Ex: a variable is an abstraction in a program that holds value

`hori_flippedImage = img_reference.transpose(Image.FLIP_LEFT_RIGHT)`

## Lossless Compression
Lossless → reconstruction of data after compression.

Ex: sending emails

![Lossless](https://github.com/arushi10/codefish/blob/main/static/assets/loseless.png)

## Lossy Compression
Lossy compression = losing data → Reduced bits in file. Lower transmission time and less storage space needed.

Ex: sending images

![Lossy](https://github.com/arushi10/codefish/blob/main/static/assets/lossy.png)

## Computer Network
A connection of devices that are capable of computing data. They send and share information with each other.

![Computer Network](https://github.com/arushi10/codefish/blob/main/static/assets/computer_network.png)

## Parallel Computing
A computational model where the program is broken into smaller operations, some at the same. Schedules tasks to execute at the same time. Done on the same computer. Comparing efficiency of solutions: done by comparing time it takes to perform the same set task

![Parallel Computing](https://github.com/arushi10/codefish/blob/main/static/assets/parallel_computing.png)

## Distributed Computing
Distributed computing is the technique of linking together multiple computer servers over a network into a cluster, to share data and to coordinate processing power. It  consists of multiple software components that are on multiple computers, but run as a single system.

![Distributed Computing](https://github.com/arushi10/codefish/blob/main/static/assets/distributed_computing.png)

## Protocol
An established set of rules that determines how data is transmitted across a network

![Protocol](https://github.com/arushi10/codefish/blob/main/static/assets/Protocol.png)

## TCP/IP
TCP/IP model is made of 4 layers
They meet at the internet layer
TCP MODEL
Several protocols in the link/network access layer (includes ethernet, wifi, etc.)
Several protocols in transport/application layer (includes TCP, UDP, HTTP)
Protocols meet at internet layer, which involves IP
Last layer is network access: focuses on hardware, ethernet cables, and network interface cards (with each network interface)

![TCPIP](https://github.com/arushi10/codefish/blob/main/static/assets/TCPIP.png)

## HTTP
DNS (Domain Name System) → begins with “https://”
The browser = application → http is anything in the browser

2 major things are happening when you type into a browser: you’re making a request and you’re expecting a response

![HTTP](https://github.com/arushi10/codefish/blob/main/static/assets/Http.jpg)

## GET
Makes database queries that do not involve updating on the server side

`@app.route('/weather', methods=['GET', 'POST'])`

![GET](https://github.com/arushi10/codefish/blob/main/static/assets/Post.png)

## POST
Diagnostic testing sequence that a computer runs to determine if necessary hardware are working correctly

`@app.route('/weather', methods=['GET', 'POST'])`

![POST](https://github.com/arushi10/codefish/blob/main/static/assets/Post.png)

## Library
List of items that can be referenced in the programming code

EX: 
`import random`
`number = random.randint(1, 100)`

## Dependencies
Essential piece of code that is vital for code to work

EX: Need main.py file to run routed pages on the website

## Import
Bring a file from one program into the one you are using

EX: 
`import random`

## Web API
(application programming interface) used for building and integrating application software

EX: Used in about us pages (referenced main.py to fetch data and ran the code using data that was fetched)

## REST
Representational State Transfer, Client is sending request to server, server is giving information at that time (what is the state of data?, that data is sent back)

![REST](https://github.com/arushi10/codefish/blob/main/static/assets/REST.png)

## FETCH
Retrieval of data by software program, script, or hardware device

`fetch('/crud/search/term/', {
                method: "POST",
                credentials: "include",
                body: JSON.stringify(body),
                cache: "no-cache",
                headers: new Headers({
                    "content-type": "application/json"
                })`

![Fetch](https://github.com/VidhiKulkarni/codefish/blob/main/static/assets/saumya_images/Fetch.JPG)


## Async
When a process operates independently of other processes
![async](https://github.com/VidhiKulkarni/codefish/blob/main/static/assets/saumya_images/async.JPG)

## Request
When you click a link on a web page, submit a form, or run a search, the browser sends an HTTP Request to the server.

ex: 
contactus page

`        <form action="https://formsubmit.co/bettanetwork123@gmail.com" method="POST">

            <label for="fname">First Name</label>
            <input type="text" id="fname" name="firstname" placeholder="Your name..">

            <label for="lname">Last Name</label>
            <input type="text" id="lname" name="lastname" placeholder="Your last name..">

            <label for="country">Country</label>
            <select id="country" name="country">
                <option value="australia">Australia</option>
                <option value="canada">Canada</option>
                <option value="usa">USA</option>
            </select>

            <label for="subject">Subject</label>
            <textarea id="subject" name="subject" placeholder="Write something.." style="height:200px"></textarea>

            <input type="submit" value="Submit">

        </form>`

## Response
An HTTP response is made by a server to a client. The aim of the response is to provide the client with the resource it requested, or inform the client that the action it requested has been carried out; or else to inform the client that an error occurred in processing its request.
![response](https://github.com/VidhiKulkarni/codefish/blob/main/static/assets/saumya_images/response.JPG)

## Blueprints
A blueprint contains a collection of views, templates, and static files. Instead of routing from the main python file, some pages can be routed from different python files. In order to do so, you must import and register the files through the main.py file. You can then add the route to the corresponding python file. The CRUD Blueprint is a collection of Python and HTML files. These files are a used to support Frontend (HTML, JavaScript) and Backend (Python, SQLALchemy). Together these files allow user to store and retrieve data.

ex: main.py, app_vidhi.py, app_prisha.py, app_saumya.py, app_arushi.py


## MVC
Model, View, Control - Model is the database you are taking data from, View is the data you are viewing (the place where you type values => goes to control), and Control refreshes the page and makes sure page has new users inputted. 
![MVC](https://github.com/VidhiKulkarni/codefish/blob/main/static/assets/saumya_images/MVC.JPG)

## Code Sequence
A basic algorithm, logical steps carried out in order

ex:
print (list)
list.sort()
print(list)


## Procedures and Functions

A procedure performs a defined set of instructions, typically receives input parameters, and returns an output result. A procedure needs to be activated, or called.

example found in code: 

> def vidhi():

>    url = "https://world-clock.p.rapidapi.com/json/utc/now"

>    headers = {
>        'x-rapidapi-host': "world-clock.p.rapidapi.com",
>        'x-rapidapi-key': "b7497e5bbbmsh13875b44b129b4dp1a492fjsnf27f047e11f5"
>    }

>    response = requests.request("GET", url, headers=headers)
>    return render_template("about us/vidhi.html", stats=response.json())



## Procedural Abstraction
write a procedure, somebody else can use procedure without understanding it

ex: print statement, image.py - used base64 and formatter, logic gates - taking an input and accomplishing task



## OOP
Object Oriented Programming; Organizes code around objects

ex: Palindrome.py, Fibonacci.py



## Class
Blueprint of data and functions

ex:

`class Palindrome:`



## Attribute
Characteristics of the class that distinguish it from other classes

ex: 

`class Palindrome:`
    `def __init__(self, candidate):`
        `self._candidate = candidate  # input string`
        `self._length = len(candidate)  # input length`
        `self._is_a_palindrome = False  # initialize status`
        `self._az09 = re.sub(r'[^a-zA-Z0-9]', '', self._candidate)  # alpha numeric characters`
        `self._analysis = []  # array of tests`
        `self._tests = 0  # counter of tests performed`


Person’s attributes -> age, name, height



## Method
Specifies how an object will be used

ex: 

`def __init__(self, candidate):`
   `self._candidate = candidate  # input string`



## Object
Collection data structure that has multiple attributes

ex: 

`list = [1, 3, 9, 5, 4, 6, 7, 8, 2]`



## CRUD
Performs operations in databases - Create, Read, Update, Delete

ex: 

`@app_crud.route('/create/', methods=["POST"])`
`def create():`
    `"""gets data from form and add it to Users table"""`
    `if request.form:`
        `po = Users(`
            `request.form.get("name"),`
            `request.form.get("email"),`
            `request.form.get("password"),`
            `request.form.get("phone")`
        `)`
        `po.create()`
    `return redirect(url_for('crud.crud'))`

`@app_crud.route('/read/', methods=["POST"])`
`def read():`
    `"""gets userid from form and obtains corresponding data from Users table"""`
    `table = []`
    `if request.form:`
        `userid = request.form.get("userid")`
        `po = user_by_id(userid)`
        `if po is not None:`
            `table = [po.read()]  # placed in list for easier/consistent use within HTML`
    `return render_template("crud.html", table=table)`

`@app_crud.route('/update/', methods=["POST"])`
`def update():`
    `"""gets userid and name from form and filters and then data in  Users table"""`
    `if request.form:`
        `userid = request.form.get("userid")`
        `name = request.form.get("name")`
        `po = user_by_id(userid)`
        `if po is not None:`
            `po.update(name)`
    `return redirect(url_for('crud.crud'))`

`@app_crud.route('/delete/', methods=["POST"])`
`def delete():`
    `"""gets userid from form delete corresponding record from Users table"""`
    `if request.form:`
        `userid = request.form.get("userid")`
        `po = user_by_id(userid)`
        `if po is not None:`
            `po.delete()`
    `return redirect(url_for('crud.crud'))`

Crud.html, attendance.html, search.html



## Sort
Arranging a list in ascending or descending order

ex: 

list = [3, 7, 21, 0, 5, 67]
def sort():
   list.sort()
   print(list)



## Linear Search
starts at one side of list, goes through term indices in order

ex:
![LinearSearch](https://github.com/VidhiKulkarni/codefish/blob/database/static/assets/Linear-Search.png)



## Binary Search
starts in middle, eliminates half, repeat until element is found or all elements are deleted

ex:

`def binary_search(arr, low, high, x):`

   `if high >= low:`

       `mid = (high + low) // 2`

       `if arr[mid] == x:`
           `return mid`

       `elif arr[mid] > x:`
           `return binary_search(arr, low, mid - 1, x)`

       `else:`
           `return binary_search(arr, mid + 1, high, x)`

   `else:`
       `return -1`


`arr = [2, 3, 4, 10, 40]`
`x = 3`

`result = binary_search(arr, 0, len(arr) - 1, x)`

`if result != -1:`
   `print("Element is present at index", str(result))`
`else:`
   `print("Element is not present in array")`

`if __name__ == "__main__":`
   `result`
