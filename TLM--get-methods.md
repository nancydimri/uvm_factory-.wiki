## GET PORT  
A component can request to receive the transaction from another component using the get port.  
Here, the consumer component will be implemented with the TLM get to port and the producer component will be implemented with the TLM get export. The implementation gives the sender a chance to define what needs to be sent to the requestor.  
 This is just the opposite of the put port which is studied above.  
Here also the port can be of two types-  
1. Blocking port  
2. Non-blocking port  

### Blocking get port  
The blocking get port is declared by -  
**Syntax-** uvm_blocking_get_port #(packet) name;    // for port    
 
            uvm_blocking_get_imp #(packet,class_name) name;   //for import 

For the uvm_blocking_get_port we only need to pass one argument which is the class name of the out transaction class where we are declaring our data, here packet is our transaction class name. In the case of uvm_blocking_get_imp, we need to pass only two arguments one is the transaction class name and the other is the class name where we are declaring the import port.  

For more clarity, let's consider below example-  
**Example**  
Step - 1: Create the transaction class for extends from the uvm_object class.  
**Code Snap**   

  
    













 