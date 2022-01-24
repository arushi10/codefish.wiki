##**Binary/Hexadecimal**
Computing is made of 0’s and 1’s for programming, with the lowest digit being a bit with 8 of them in a byte. Hexidecimal is essentially a group of 4 bits


##**Bit**
Is a binary digit and is the most basic unit of data in computing 

 **Nibble**
A nibble is 4 binary digits that can be conveniently represented by one hexadecimal digit.  
nibble is considered as "edible data" like bit and byte. There is 0.25 nibble in one bit and 2 in a byte.

 Byte
A unit of data memory that is about 8 bits or 2 nibbles. Again this is considered “edible data”



 **Lossless/Lossy Compression**
Lossy compression is one form of data compression where the size of the file is reduced
 by getting rid of data inside. 
Lossless is a class of data compression algorithms that allows the original data to be 
recreated after it was compressed. 
A common example of this is the images we use in IntelliJ. When we drag a png image is compressed 
and is transferred into our program/ web design, however often data is lost but thanks to 
lossy/lossless compression this data is mostly restored.
![lossless](https://github.com/VidhiKulkarni/codefish/blob/main/images/vocab.JPG)
![lossy](https://github.com/VidhiKulkarni/codefish/blob/main/images/lossy.JPG)
**Metadata**
Metadata is information about a certain item's content like an image, the metadata would be its size, color, etc. It’s primarily data on the front end that provides a certain level of data like image formatting.

![Meta](https://github.com/VidhiKulkarni/codefish/blob/main/images/Metadata.JPG)

**Computer Network,  Parallel/Distributed computing**
Refers to connected devices that share data with each other interchangeably. Communication protocols are used to transmit data.

![CP](https://github.com/VidhiKulkarni/codefish/blob/main/images/Parrelel.JPG)

**Distributed computing** uses multiple processors to process tasks simultaneously, whereas d**istributed parallel computing** uses many different devices to process those tasks. This communication network uses protocols such as TCP/IP, HTTP, GET, POST

**Protocol, **
A system of rules that allows two or more computers to communicate.

**TCP/IP,**
Transmission control protocol/ internet protocol is a networking protocol that allows computers to communicate over the internet. It is made up of 4 layers. The data link layer is the first top layer that handles the physical part. The next is the internet layer which controls the movement of packets around the network. The transport layer is what provides a reliable data connection between two devices. The application layer is the group of applications that require network communication.   IP is the part that obtains the address to which data is sent. TCP is responsible for data delivery once that IP address has been found.
** HTTP** 
HyperText Transfer Protocol is the communications protocol used to connect to Web servers on the Internet
**GET**
Required data in the URL is requested

`@app.route('/to_do_list', methods=['GET', 'POST'])`

**POST**
attaches data to the requested body

`@app.route('/to_do_list', methods=['GET', 'POST'])`


****MVC****

The Model-View-Controller (MVC) is an architectural pattern that separates an application into three main logical components: the model, the view, and the controller. Each of these components is built to handle specific development aspects of an application. 

Model- This code is the database to retrieve the data 
View- Front end code that displays the data
Control CRUD operations

** CRUD**, 
create, read, update, and delete (CRUD) are the four basic operations of database

Create-Data is created and added into the certain database 
`@app_crud.route('/create/', methods=["POST"]) def create():`



Read- this is where the data is portrayed  
`@app_crud.route('/read/', methods=["POST"]) def read():`




Update- Keeps the data from the database updated
`@app_crud.route('/update/', methods=["POST"]) def update():`




Delete- Removes the unwanted data
`@app_crud.route('/delete/', methods=["POST"]) def delete():`
 **WebApi**-
 
FETC, Async, REST

**Fetch** is basically to extract data from memory or a database asynchronously in order to process it
 
**Async** is a utility module that provides straightforward, powerful functions for working with asynchronous JavaScript. It updates the data automatically


**REST API**(Representational State Transfer) is an architectural style 
for developing web services, it is when the data is constantly being pulled from the database

**WEB API**
Gets data from databases and displays it to the user on the interface
![WApi](https://github.com/VidhiKulkarni/codefish/blob/main/images/Api.JPG)
**OOP**
Object-oriented programming is usually used in Java and is primarily focused on objects and the way that they interact.

**Class**
Template for the creation of objects
Attribute, 
 Object-oriented programming classes and objects have attributes which are basically data stored inside a class or instance
**Method**
A method in the context of object-oriented programming is a procedure or function associated with a class
** Object**
An object stores its state in fields (variables in some programming languages) 
and exposes its behavior through methods (functions in some programming languages)
**Procedures/Functions**, 
Functions perform tasks and functions give information.



**Data/procedural Abstraction**
Data abstraction is a core concept in OOP and is commonly used in python,
 It is essentially the process of simplifying the complexity of a program by hiding unnecessary 
information from users. procedural Abstraction is essentially the process of not knowing the procedures code 
but constructing using classes, methods, and parameters.

. 
**Sort**
List arrangement in order which supports the linear search
** Search-Linear/Binary**
 A linear search works by looking at each element 
in a list of data until it either finds the target or reaches the end.
 Whereas binary divides data in half continuously until target data is found.

**Blueprints**
High-level plan of development idea in a high level of detail prior to programming the actual technical. It is simply a template that is an extension and can be connected to the development of programs. 

**Library**
Library of code reference to be used
![IMp](https://github.com/VidhiKulkarni/codefish/blob/main/images/import.JPG)
**Import**
Will "import" file into your project
![IMp](https://github.com/VidhiKulkarni/codefish/blob/main/images/import.JPG)


**Dependencies**
Needed parts of code in the program