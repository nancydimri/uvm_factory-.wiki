## TLM GET PORT  
A component can request to receive the transaction from another component using the get port.  
Here, the consumer component will be implemented with the TLM get to port and the producer component will be implemented with the TLM get export. The implementation gives the sender a chance to define what needs to be sent to the requestor.  

![get_method drawio](https://user-images.githubusercontent.com/110443268/200162518-b6f085b8-81bc-40ec-8483-b201cf3b4d78.png)
          
           fig-1 Block diagram for get method tlm ports 
  
 This is just the opposite of the put port which is studied above.  
Here also the port can be of two types-  
1. Blocking port  
2. Non-blocking port  

### Blocking get port  
The blocking get port is declared by -  
**Syntax-** `uvm_blocking_get_port #(packet) name;    // for port `   
 
           ` uvm_blocking_get_imp #(packet,class_name) name;   //for import `

For the uvm_blocking_get_port we only need to pass one argument which is the class name of the out transaction class where we are declaring our data, here packet is our transaction class name. In the case of uvm_blocking_get_imp, we need to pass only two arguments one is the transaction class name and the other is the class name where we are declaring the import port.  

For more clarity, let's consider below example-  
**Example**  
  
Step - 1: Create the transaction class for extends from the uvm_object class.  
**Code Snap**     
   
    class transaction extends uvm_object;     
      
    rand bit [3:0] a;   
    rand bit [4:0] b;   

    `uvm_object_utils_begin(transaction)   
    `uvm_field_int(a,UVM_DEFAULT)   
    `uvm_field_int(b,UVM_BIN)   
    `uvm_object_utils_end   

    function new (string st="transaction");   
    super.new(st);   
    endfunction   
    endclass   

 The above code snap is of transaction class extends from the uvm_object class.`uvm_object_utils(transaction) is used to register the class. Declaring two data members 'a' and 'b'.Function new is a constructor for transaction class.  

**Step-2**  
Now we need to write the code for the sender and receiver class for transferring the data using the TLM ports.  
**Code Snap**   

    class sender extends uvm_component;     
    `uvm_component_utils(sender);   
    uvm_blocking_get_imp #(transaction,sender) get_imp;   
    transaction trans;   
    function new ( string name ="sender",uvm_component parent = null);   
    super.new(name,parent);   
    endfunction   


    virtual function void build_phase(uvm_phase phase);   
    super.build_phase(phase);   
    get_imp=new("get_imp",this);   
    endfunction   

    virtual task get(output transaction trans);    
    trans=new();  // create new packet   
    void'(trans.randomize());   
    #5   

    `uvm_info("Sender","Reciever has requested for transaction",UVM_NONE);   
    trans.print(uvm_default_table_printer);   
    endtask   
    endclass   

Here the class 'sender' extends from uvm_component class which is used to send the transaction. The  uvm_blocking_get_imp  is used as a TLM port and passes two arguments#(transaction, sender)  one is the packet class and the other is the sender class name where the port is using #(transaction, sender). In the build_phase, we are building the import port. Declaring a task get() [build-in task] in which memory creation and randomization have occurred and then after 5ns, this class received the request from the receiver class. At last, data is printed in table format.  

**Step-3**  
The below code is for the receiving class.  
**Code Snap**  

     class receiver extends uvm_component;      
     `uvm_component_utils(receiver)      
     uvm_blocking_get_port #(transaction) get_port;         

     function new (string name ="receiver",uvm_component parent=null);      
     super.new(name,parent);      
     endfunction      

    virtual function void build_phase(uvm_phase phase);      
    get_port=new("get_port",this);      
    endfunction       

    virtual task run_phase(uvm_phase phase);      
    transaction trans;      
    phase.raise_objection(this);      
    for(int i=0;i<=4;i++)begin      
    get_port.get(trans);      
    `uvm_info("Reciever", "Just now received a transaction from the receiver",UVM_NONE)      
    phase.print(uvm_default_table_printer);      
    end      
    phase.drop_objection(this);      
    endtask       

    endclass      

Here, the receiving class getport is uvm_blocking_get_port to receive the transaction. The build phase is used to build the get port and the run phase is used to get the transaction from the sender. Inside the run phase,we are creating the objection and after getting the transaction drop the objection.  

**Step-4**  
Now need to create the connection between the sender and receiver  
**Code Snap**  
  
    class my_test extends uvm_test;    
    `uvm_component_utils(my_test)   
    sender sndr;   
    receiver rcvr;   
    function new(string name = "my_test",uvm_component parent =null);   
    super.new(name,parent);   
    endfunction   

    virtual function void build_phase(uvm_phase phase);   
    super.build_phase(phase);   

    sndr=sender::type_id::create("sndr",this);       
    rcvr=receiver::type_id::create("rcvr",this);   
    endfunction   

    //Connection between sender to receiver   
    virtual function void connect_phase(uvm_phase phase);   
    //super.connect_phase(phase);   
    rcvr.get_port.connect(sndr.get_imp);   
    endfunction   

    endclass   

Here, the my_test class is extended from uvm_test class. In the build_phase, we create sender and receiver class type_id using create method. For the connection between sender and receiver, we are using the connect phase.  

**Output Snap**  

The below output snap shows the receiver gets data packets for two times from the sender and time delay is also shows the blocking nature of port.    

<img width="926" alt="block" src="https://user-images.githubusercontent.com/110443268/200161553-30ce3172-4dc5-4919-aa7b-3b73d85258cc.png">

                    fig0no-2: Output for blocking TLM port 

***
### Non-blocking TLM getport  
The non_blocking get port is declared by -
**Syntax-**  
`uvm_nonblocking_port #(transaction) name_of_port`   
       or 
`uvm_nonblocking_exp #(transaction,class_name) name_of_port`  
  
For using the non-blocking ports we should know two methods and these are -  
**1.try_get**  
The sender tries to see get is successful or not.  
 
**2.can_get**
See if the seder is ready to transfer or not.  

**Using try_get method**  
Firstly create a transaction class for data packets.  Same as above step-1 for blocking get method.  
After that, we need to create a sender class which sends the transaction. Let's see the below code -
**Code Snap**  

     // Creating a sender class which extends uvm_component class   
     class sender extends uvm_component;   
     `uvm_component_utils(sender);   
     uvm_nonblocking_get_imp #(transaction,sender) get_imp;   
     transaction trans;   
     function new ( string name ="sender",uvm_component parent = null);   
     super.new(name,parent);   
     endfunction   


     virtual function void build_phase(uvm_phase phase);   
     super.build_phase(phase);   
     get_imp=new("get_imp",this);   
     endfunction   

     virtual function bit try_get(output transaction trans);   
     trans=new();  // create new packet   

     void'(trans.randomize());   
     `uvm_info("Sender","receiver has requested for the transaction",UVM_NONE);   
     trans.print(uvm_default_table_printer);   
     return 1;   
     endfunction         

     virtual function bit can_get();   
     endfunction   

     endclass   

In the above code, declaring one non-blocking port which is uvm_nonblocking_imp. As the try_get method is a function, we can not give a delay inside it and hence it will not show any blocking behaviour. After receiving a request from the receiver it will send the transactions. 
  
After declaring the sender component, now need to create a receiver component class. The below code is for the receiver component which also extends from uvm_component class.   
      
**Code Snap**  
    
    // Creating a receiver class  
    class receiver extends uvm_component;   
    `uvm_component_utils(receiver)   
    uvm_nonblocking_get_port #(transaction) get_port;   

    function new (string name ="receiver",uvm_component parent=null);   
    super.new(name,parent);   
    endfunction   

    virtual function void build_phase(uvm_phase phase);   
    super.build_phase(phase);   
    get_port=new("get_port",this);   
    endfunction   

    virtual task run_phase(uvm_phase phase);   
    transaction trans;   
    phase.raise_objection(this);   
    for(int i=0;i<=4;i++)begin   
    if(get_port.try_get(trans))   
    `uvm_info("receiver","Just now received transaction from receiver",UVM_NONE)         
    else   
    `uvm_info("receiver", "Transaction not received",UVM_NONE)      

    phase.print(uvm_default_table_printer);      
    `uvm_info("receiver", "DONE",UVM_NONE)   
    end   
    phase.drop_objection(this);   
    endtask   

    endclass    

  The above is for the receiver component. In the run_phase, here we are using for loop for getting the transaction 2 times if the sender sends the transaction.  

**Output Snap**  
The below output snap shows that first receiver has to request for transaction data then only will send tor transfer the data.  


<img width="903" alt="try" src="https://user-images.githubusercontent.com/110443268/200161570-7d516d2e-6b05-408d-a85a-eb87df8f90fe.png">
                     
                                Fig -no :   - Output of TLM get port using non_blocking try method  

**Using can_get method**  
In this method, to see whether the sender is ready to transfer the data packets or not.  
Instead of directly trying to get the packet the receiver can first see whether the sender is ready or not. Below code snap for the sender and receiver component gives a clear idea about the can_get method.    
Sender component code-  

**Code Snap**  

    // Creating a sender class which extends uvm_component class   
    class sender extends uvm_component;   
    `uvm_component_utils(sender);   
    uvm_nonblocking_get_imp #(transaction,sender) get_imp;   
    transaction trans;   
    function new ( string name ="sender",uvm_component parent = null);   
    super.new(name,parent);   
    endfunction   


    virtual function void build_phase(uvm_phase phase);   
    super.build_phase(phase);   
    get_imp=new("get_imp",this);     
    endfunction   

    virtual function bit try_get(output transaction trans);     
    trans=new();  // create new packet   

    void'(trans.randomize());   
    `uvm_info("Sender","Reciever has requested for the transaction",UVM_NONE);   
    trans.print(uvm_default_table_printer);   
    return 1;   
    endfunction   

    virtual function bit can_get();   
    bit ready;     
    void'( std::randomize(ready)with{ready dist{0:/80,1:/10};});   
    return ready;   
    endfunction      

    endclass   

Here the function can_get is using the inline constraint for weight distribution. So that it will create the probability concept for data packets occurring.  




Now, code for receiving component.  

**Code snap**  

    // Creating a receiver class   
    class receiver extends uvm_component;   
    `uvm_component_utils(receiver)   
    uvm_nonblocking_get_port #(transaction) get_port;   

    function new (string name ="receiver",uvm_component parent=null);   
    super.new(name,parent);   
    endfunction      

    virtual function void build_phase(uvm_phase phase);   
    super.build_phase(phase);   
    get_port=new("get_port",this);   
    endfunction   

    virtual task run_phase(uvm_phase phase);   
    transaction trans;   
    phase.raise_objection(this);   
    for(int i=0;i<=4;i++)begin   
    while(!get_port.can_get())begin   
    #10 `uvm_info("Reciever","Check can_get() is ready",UVM_NONE)      
    end      
    `uvm_info("Receiver","Sender is ready,get transaction now",UVM_NONE)      
    if(get_port.try_get(trans))   
    `uvm_info("Reciever","Just now received transaction from receiver",UVM_NONE)   
    else   
    `uvm_info("Receiver","Transaction not received",UVM_NONE)        

    phase.print(uvm_default_table_printer);   
    `uvm_info("Reciever","DONE",UVM_NONE)   
    end  
    phase.drop_objection(this);   
    endtask      
    endclass   

The above code shows the working of receiving component.  
 
**Output Snap**  
  
<img width="920" alt="can1" src="https://user-images.githubusercontent.com/110443268/200185263-d71a21f8-590e-4ea7-a7d4-523aef7fb881.png">
<img width="916" alt="can2" src="https://user-images.githubusercontent.com/110443268/200185265-afab3f40-5ff6-4454-841e-2842232b31c6.png">
 
                             fig-no-4 :Output for can_get port method
The above snap is for the output of the can_get method.    










 