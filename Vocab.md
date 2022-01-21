# Vocab

Binary/Hexadecimal - Binary is characters represented using 0’s and 1’s, and a hexadecimal is a base 16 system used to represent characters, numbers and colors. 
* **Ex.** 110100, 7B316

Bit - A single binary digit, represented with a 0 or 1, and is the smallest piece of code. 
* **Ex.** 0, 1

Nibble - A hexadecimal unit, and is represented using 4 bits. 
* **Ex.** 0000 → 0

Byte - A single character, and is represented using 8 bits. 
* **Ex.** 1111 1111 → 255

Lossless/Lossy Compression - Lossless allows no data to be lost when compressing data and can rebuild the original code perfectly, while lossy compression looses data while getting compressed, meaning some code is lost and the original code can’t be recovered normally. 
* **Ex.** PNG as lossless, JPG as Lossy

Metadata - Data that gives information about other data. 
* **Ex.** A student would have the metadata of grade and age.

Computer Network - The ability for computers to connect with each other, send and receive data, information, and resources.

Parallel/Distributed computing - This are way computers work together and by themselves. Parallel computing is when the computer does different things at the same time to save time. While Distributed computing is when different computers work together to do the same task. 
* **Ex.** A Google search

Protocol - A set of rules/instructions to follow when something occurs. 
* **Ex.** IP or Ethernet

TCP/IP - Internet Protocol, or IP, is the unique address which data is being sent to, and Transmission Control Protocol, or TCP, is the process in which data is sent to the IP.
* **Ex.** 192.158.1.38

HTTP - HyperText Transfer Protocol is a protocol that allows people to communicate data with each other by transmitting data to and from clients and servers.
* **Ex. https**://www.spanishdict.com/

GET - Supplies data, and includes all of the data inside of the URL
* **Ex.** `@app.route('/kdr', methods=['GET', 'POST'])`

POST - Provides data straight to the server rather than the URL
* **Ex.** `@app.route('/kdr', methods=['GET', 'POST'])`

MVC - Model, View, and Controller used to develop user interfaces. View is what you see, controller user input, and model is the logic of the page.

CRUD - Create, Read, Update, and Delete parts of database.

FETCH - talks and gets data using a software program.

Async - Something that happens in the background of loading, and doesn’t need a user input to function.

REST - Representational State Transfer, A standard that all APIs have to follow in order to be used.

API/Library - An API is a set of information that allows 2 mediums to communicate with each other. 
* **Ex.** ` 

    @app.route('/weather/', methods=['GET', 'POST'])

    def weather():

    countrycode = ['105391811', '105368361', '105359777', '105341704', '105393052', '105392171']

    dictionarymasterlist = []  # this creates an empty list that all the dictionaries go into

    for item in countrycode:  # this is a for loop for all the country codes so that each one gets a response

        url = "https://foreca-weather.p.rapidapi.com/observation/latest/" + item

        querystring = {"lang": "en"}

        headers = {

            'x-rapidapi-host': "foreca-weather.p.rapidapi.com",

            'x-rapidapi-key': "00a6319afcmshb59ecb31e0a9dbap1c6de4jsn4b86a9198483"

        }

        response = requests.request("GET", url, headers=headers, params=querystring)

        list_of_dictionaries2 = response.json().get('observations')

        dictionarymasterlist = dictionarymasterlist + list_of_dictionaries2

    print('WEATHER INFO')

    print(dictionarymasterlist)

    return render_template("layouts/weather.html", weather=dictionarymasterlist)

    fivestars_list = []

    fourstars_list = []

    threestars_list = []

    twostars_list = []

    onestar_list = [] 

`

OOP - Object Oriented Programming, contains data and code and relies on classes

Class - A code template for creating objects and assigning them functions or attributes

Attribute - A changeable property in coding that can be set to certain values

Method - A procedure that defines the objects inside of a class

Object - A piece of code that can be assigned classes and attributes to perform actions

Procedures/Functions - A set of code that will perform a task, and will repeat the task whenever it is called upon.
* **Ex.** `def weather():`

Data/Procedural Abstraction - Separation and simplification of data from its original source
* **Ex.** metadata --> information

Sort - A rearranging operation done in an array or list

Search-Linear/Binary - Methods for finding an element in a list. Linear searches the list one by one, Binary repeated cuts the list in half and searches the segments

Blueprints - A plan or outline of software used before the actual creation of the software.





