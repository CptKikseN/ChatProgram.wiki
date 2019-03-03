To be able to chat you have to ensure that the ip address and port number is the same in all the Clients, and that the Server code has the same port number as well. In the client code the ip address can be changed in line 21 and the port number can be changed in line 30; the codelines is illustrated below:

21 `string ipAddress = "172.20.10.3"`

30 `int portNumber = 33000`

In the server code you only need to change the port number to be the same, which can be found on line 70 in the server code. Codeline illustrated below:  

70 `infoFromAddr = getaddrinfo(NULL, "33000", &serverParameters, &results);`