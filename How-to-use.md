To be able to use the chat program,  you have to ensure that the port number is the same in all the clients and the server. The IP address used for the clients must be the same as that of the server. In the client code, the IP address can be changed in line 21 and the port number can be changed in line 30; the codelines is illustrated below:

21 `string ipAddress = "172.20.10.3"`

30 `int portNumber = 33000`

In the server code you only need to change the port number to be the same, which can be found on line 70 in the server code. Codeline illustrated below:  

70 `infoFromAddr = getaddrinfo(NULL, "33000", &serverParameters, &results);`