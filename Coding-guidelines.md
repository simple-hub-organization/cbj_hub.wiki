
# Coding syntax
We are using lint to do all the syntax checking on the code, it will show wrong syntax as warnings. 
All you need to do is to **not leave behind any warnings** on your code.


## Architecture

This is the structure of the code 

<p align="center">
<img src="https://user-images.githubusercontent.com/9304740/127879736-0b9de144-aa23-49bc-84b4-39b26e6f8bc0.png" width="250">
</p>

The code is based on DDD (Domain-Driven Design) principles, you can learn it from [here](https://www.youtube.com/watch?v=RMiN59x3uH0&list=PLB6lc7nQ1n4iS5p-IezFFgqP6YvAJy84U).

**Architecture diagram:**

<p align="center">
<img src="https://resocoder.com/wp-content/uploads/2020/03/DDD-Flutter-Diagram-v3.svg" width="400">
</p>

**Summery of the Architecture**


Presentation:
Will show the user interface.
This layer dose not exist in this project as it runs in the background.


Application:
From this layer we execute the abstract class in the next layer (domain) with getit and injection, this way we can route the code automatically to run our chosen environment implementation of the abstract class.  


Domain:
Only place that contains the business logic, will not be dependent on the other layers.


Infrastructure:
Data that is stored and API are placed here, only place in the code that will have try catch exceptions!.

