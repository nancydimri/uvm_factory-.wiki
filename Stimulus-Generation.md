
## Creating/using Sequences  
A sequence is an object where transactions are going to be generated. Sequences are made up of several data items with different scenarios. Sequences can do operations on sequence items and also create sub-sequences.  
 
_A sequence generates a series of sequence_items and sends it to the driver via the sequencer._    
## Advantage of using sequences  
We can develop multiple test cases without having knowledge of the design's protocol. We need to think about various test scenarios based on which we can define sequences that can be used to generate the stimulus based on the constraints that we are writing.  
  
## Sequence Creation  
The sequence is written by extending from uvm_sequence. uvm_sequence is derived from an uvm_sequence_item. A sequence is parameterized with the type of sequence_item, this defines the type of the item sequence that will send/receive to/from the driver.  

**Sequence Generation**
 
![uvm_generation_](https://user-images.githubusercontent.com/110443268/198511884-55516b80-cf23-4a61-8e04-86cb1b4b37dd.png)

                      fig no. -1 : Sequence Generation 

## Sequence item flow  
As we know, the sequencer is the mediator between the sequence and the driver for communication.  
The below table shows the flow of sequence and driver.  
|S.No.|Sequence|Driver|
|-----|-----|----|
|1.|Wait for the request from the driver|Send the request to get the sequence item.|
|2.|Generate the transaction(sequence item)| Wait for the sequence item.|
|3.|Gives the sequence item to the driver| Drives the sequence item to DUT.|
|4.|Wait for acknowledgement or response| Send the acknowledgement or response|

**Explanation**  
For sequence, there are three predefined methods are there and these are-  
**1.start_item(req)-**  
This predefined method is used for waiting for the request and once the request generates, it unblocks and will generate the transaction. It is not mandatory to create the item without creating the item, we can use a predefined method(start_item(req)).   
If we want to create_item (a user-defined) request.   

**Syntax**   
`req = **_seq_item::type_id::create(“req”);`    
  This will create and initialize* a sequence_item or sequence*initialize – initialized to communicate with the specified sequencer.  

**2.req.randomize**  
For generating the transaction req. randomize()method is used. It generates the transaction and sends it to the driver for acknowledgment.  
 
**3.finish_item(req)**  
This method gives the sequence to the driver and waits for the acknowledgement.  

Apart from these three, few predefined methods are there and these are-  

**wait_for_grant()**   
This method call is blocking, execution will be blocked until the method returns.
1. This method issues a request to the current sequencer.  
2. The sequencer grants on getting get_next_item() request from the driver.
  
**send_request(req,re-randomize)**  
re-randomize = 0 or re-randomize = 1; 
 
 Send the requested item to the sequencer, which will forward it to the driver. If the re-randomize the bit is set, the item will be randomized before being sent to the driver.   

**wait_for_item_done()**  
 This call is optional. This task will block until the driver calls item_done or put.  

**get_current_item()**  
Returns the requested item currently being executed by the sequencer. If the sequencer is not currently executing an item, this method will return null.  

**get_response(rsp)**  
 This receives the response from the driver.  

**Example**  
  
`task body();`  
`start_item();`  
`req.randomize();`  
`finish_item(req);`  
`endtask;`  

body() is the main method used to write the sequences while pre_body() and post_body() are useful callbacks to be used if required.   

**Example**    
Here, in this example, we will get the proper structure for the complete uvm code.   
   

Before jumping to the sequence-related code example we need to understand about sequence_item class.  
  
The below code gives us a clear picture of sequence_item class.   
   
**Code Snap**  
        
    class transaction extends uvm_sequence_item;      
    rand bit [6:0] a;    
    rand bit [3:0] b;    
    rand  bit [3:0] y;    
    `uvm_object_utils_begin(transaction)   
    `uvm_field_int(a,UVM_DEC)   
    `uvm_field_int(b,UVM_HEX)   
    `uvm_field_int(y,UVM_ALL_ON)   
    `uvm_object_utils_end    
     function new(input string name="transaction");   
       super.new(name);   
     endfunction   

     endclass : transaction   
   
**Explaination**   
Here, we are creating a transaction class by extending the uvm_sequence item. In this class, we are declaring the properties. Using the `uvm_object_utils_begin() register the class "transaction".Inside this, using uvm_fielde_*(variable, flag) as per uvm code guidance and at last, use uvm_object_utils_end to end the operation. After that using function new constructor for the "transaction" class.   

Now after the sequence item class next step is sequence. The below code gives an idea about the sequence -     

**Code Snap**  

      class sequence1 extends uvm_sequence#(transaction);   
        `uvm_object_utils(sequence1)    

        function new(input string name="sequence1");     
        super.new(name);     
        endfunction      
       transaction trans;   
       virtual task pre_body();   
       `uvm_info("SEQ1","Pre-Body",UVM_MEDIUM)   
       endtask   

       virtual task body();   

      `uvm_info("SEQ1","Body",UVM_MEDIUM)   

       `uvm_info("SEQ1","Sequence item is created", UVM_NONE)   
       trans= transaction::type_id::create("trans");   
       `uvm_info("SEQ1","Waiting for the Grant from Driver", UVM_NONE)   
        wait_for_grant();   
        `uvm_info("SEQ1","Grant received now randomizing the data", UVM_NONE)   
        assert(trans.randomize());   
        trans.print();   
       `uvm_info("SEQ1","Randomization done and now sent a request to the driver", UVM_NONE)   
   
       send_request(trans);   
       `uvm_info("SEQ1","Waiting for item done response from driver",UVM_NONE)   
        wait_for_item_done();   
        `uvm_info("SEQ1","SEQ ended",UVM_NONE)   
         endtask   

         virtual task post_body();   
         `uvm_info("SEQ1","Post-Body",UVM_NONE)   
         endtask   

        endclass   

   
**Explanation**  

As we know the uvm_sequence class is a parameterised class. Here, we are creating a class "sequence1" by extending the uvm_sequence class and passing a  parameter "transaction" which is our extended class of uvm_sequence_item where we ate creating data transactions. As these are object classes, we need to register it using `uvm_object_utils(). Function new for creating a memory block for the class (same as system Verilog). We can define the predefined methods inside the body() method which is already present in the uvm_sequence class. Here, we are using the object "trans" to the transaction class and creating it using the create() method. Firstly the sequence is waiting for the driver's response using the wait_for_grant() method. Once the grant is received it will randomize the transactions using randomize() function. Then it will create a send request to the driver using the send_request() method. Once the request is received wait_for_item() method will be executed. 



***

For drivers, there are mainly below methods -   
 
**1.get_next_item(req)**  
This method is used to send the request to get the sequence item and then wait for the sequence items.  After the execution of the finish_item(req), get_item(req) will be unblocked and have the transaction information.  
  
**2. User-defined task**  
Using that transaction information to drive to the DUT and driving the information to DUT is completely protocol dependent which means the UVM developer cannot come up with predefined methods. So, the driver of the data can be achieved by user-defined tasks. Once the stimulus has been driven to the DUT, if the DUT is giving any response, then that response is sent back to the sequence.  
 
**3.item_done()**  
That response is sent back by using the item_done() to the sequence.   

**Example**  
`task run_phase(uvm_phase phase);`  
`get_next_item(req);`  
`//user-defined task;`  
`item_done();`  
`endtask`  


Execution of the body method only finishes after the execution of the driver methods.  
 
**Code Snap**  
The below example gives more clarity about the working of the driver.  
Here, we are using the run_phase because the driver is a component and we can make use of phase to write the executable logic.  
  
**Code Snap**  


    class driver extends uvm_driver#(transaction);   

    `uvm_component_utils(driver)   

    transaction t;   

    function new(input string name="driver",uvm_component parent = null);   
       super.new(name,parent);   
    endfunction   

     virtual function void build_phase(uvm_phase phase);   
     super.build_phase(phase);   
     t=transaction::type_id::create("t");   
     endfunction   

     virtual task run_phase(uvm_phase phase);   
     forever begin   
     seq_item_port.get_next_item(t);   
         /////////////////   
     seq_item_port.item_done();   
     end   
     endtask   

     endclass :driver   


**Explanation**  
 
As we know same as uvm_sequence class, the uvm_sequence driver is also a parameterised class. Here, we are creating the driver class by extending the uvm_driver class. Here, we are using the build phase for building the transaction in this class. Then run phase is using the predefined methods because the run phase is used for time-consuming operations. seq_item_port.get_next_item(t) is used to send a request to the sequence for getting the transaction. Once the item is sent and the operation is done seq_item_port.item_done() will executed.  



Now, after sequence item , we need to create agent class.  

**Code Snap**   

   class agent extends uvm_agent;   

     `uvm_component_utils(agent)   
     driver d;   
     uvm_sequencer #(transaction) seqr;   

      function new(string name="agent",uvm_component parent=null);   
      super.new(name,parent);   
      endfunction   

      virtual function void build_phase(uvm_phase phase);   
       super.build_phase(phase);   
       d=driver::type_id::create("d",this);   
       seqr=uvm_sequencer#(transaction)::type_id::create("seqr",this);   
       endfunction   

      virtual function void connect_phase(uvm_phase phase);   
      super.connect_phase(phase);   
      d.seq_item_port.connect(seqr.seq_item_export);   
      endfunction   

      endclass   

**Explanation**  
Here, we are creating an agent class "agent" by extending the uvm_agent class which is already present in the object class. Using `uvm_component_util , we are registering our "agent" class. After that declare the object for the driver and sequencer class. Then, create the constructor [function new()]  for the class "agent". Inside the build phase create the driver and sequencer using the "factory create method". Inside the connect phase, connecting the driver and sequencer.


Now, after this, we need to create an environment class.  

**Code Snap**

   class environment extends uvm_env;   

     `uvm_component_utils(environment)   
     agent a;   
     function new(string name="environment",uvm_component parent=null);   
     super.new(name,parent);   
     endfunction   

     virtual function void build_phase(uvm_phase phase);    
     super.build_phase(phase);    
     a=agent::type_id::create("a",this);   
     endfunction   

    endclass      
   
**Explanation**   
  
Here, we are creating the "environment" class by extending the uvm_env class which is already predefined in the uvm_object class. Using `uvm_component_utils() for registering the class. Then, in the next line create an object to the "agent" class. After that declare a constructor function new for the environment class. Inside the bulid_phase, build the "agent" class.  


Now, after creating an environment class we need to create test class. Below code is showing the creation of the test class.  

**Code Snap** 

    class test extends uvm_test;   
    `uvm_component_utils(test)   

    sequence1 s;   
    environment env;   

    function new(string name="test",uvm_component parent=null);   
     super.new(name,parent);   
     endfunction      

    virtual function void build_phase(uvm_phase phase);   
     super.build_phase(phase);   
     env = environment::type_id::create("env",this);   
     s=sequence1::type_id::create("s");    
     endfunction   

     virtual task run_phase(uvm_phase phase);   
     phase.raise_objection(this);   

     s.start(env.a.seqr);   

     phase.drop_objection(this);   
     endtask   

     endclass      

**Explanation**   
Here, we are declaring the class "test" by extending the uvm_test. Declaring the object for sequence and environment. After that, use the function new constructor for the "test" class. Inside the build_phase, build the "environment" and the "sequence1" class using the factory create method. Inside the run_phase, we raise the objection and then use the start method, where the source is a sequence and the destination is a sequencer. After completion of the task drop the objection.       


At last, we are writing the module. Below code snap is for module creation.    
   
           module tb;      
       initial begin      
           run_test("test");   
        end   
     endmodule   

**Explanation**    
Now, the final step is to declare the module. run_test is the predefined function.  
  
**Output Snap**   
Below output snap shows all the method exution which we declared in the code. Here, in output we can see the random values of the variable a,band y.  
   

<img width="949" alt="seq1" src="https://user-images.githubusercontent.com/110443268/198863273-1cc82ebf-e3b0-4519-9e18-08e0808470a2.png">

                 fig no.-2 : Output  

