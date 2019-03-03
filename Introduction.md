The program “ChatProgram” is chat with a single server that can manage multiple clients. ChatProgram uses the internet protocol TCP (Transmission Control Protocol). This is visible in the program where the **SOCKET** is identified. Using the **SOCK_STREAM** parameter. 

TCP is used to ensure that the data arrives error-free and in a prober order. Since the program is a chat, the amount of data that needs to be send back and forth is limited compared to a video game (where UDP might be more beneficial).

The **AF_INET** parameter tells the socket to use IPv4. During development **AF_UNSPEC** was used in the beginning, which automatically decide whether to use Ipv4 or Ipv6. We could however not get the code to work with **AF_UNSPEC**.  