![](https://github.com/gobongbob/Learn-ON/blob/main/readimg/rpc.png)  

RPC model
  
Why?  
: When implementing Learn ON, I thought about how Learn ON can continue to expand and grow in terms of function and business and maintain after Corona 19.  
: In that sense, when configuring the client and server, we thought about how we could add features or expand our business at low maintenance and additional development costs.  
: As a result, using the RPC protocol, the client and server can communicate, enabling flexible functionality to be expanded.  
  
Week point  
: Using the RPC protocol, the need to implement a process that acts as a Stub code, and the interaction of each server in the development process has become a major problem as it operates based on different languages.  
: This resulted in more development time than previously used methods, and more time was spent designing the architecture than development itself.  
  
Solution  
: Although the initial development cost was relatively high, we decided to risk the initial investment in human resources and time-consuming risks as the initial architecture must be implemented in this way to efficiently implement new features such as translation functions.  
: There is no time to implement stub parts that are implemented in raw code. So this part was able to automatically communicate a certain status to a trigger via Amazon lambda, breaking away from the form of an ideal RPC protocol, but was successful in implementing similar features.