
## Creating/using Sequences  
A sequence is an object where transactions are going to be generated. Sequences are made up of several data items with different scenarios. Sequences can do operations on sequence items and also create sub-sequences.  
 
_A sequence generates a series of sequence_items and sends it to the driver via the sequencer._    
## Advantage of using sequences  
We can develop multiple test cases without having knowledge of the design's protocol. We need to think about various test scenarios based on which we can define sequences that can be used to generate the stimulus based on the constraints that we are writing.  
  
## Sequence Creation  
The sequence is written by extending from uvm_sequence. uvm_sequence is derived from an uvm_sequence_item. A sequence is parameterized with the type of sequence_item, this defines the type of the item sequence that will send/receive to/from the driver.  
**Sequence Generation**
 (dia)  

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
For generating the transaction req.randomize()method is used. It generates the transaction and sends it to the driver for acknowledgement.  
 
**3.finish_item(req)**  
This method gives the sequence to the driver and waits for the acknowledgement.  

Apart from these three, few predefined methods are there and these are-  

**wait_for_grant()**   
This method call is blocking, Execution will be blocked until the method returns.
1. This method issues a request to the current sequencer.  
2.The sequencer grants on getting get_next_item() request from driver
  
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

Here. we are using the run_phase because the driver is a component and we can make use of phase to write the executable logic.  


Execution of the body(0 method only finishes after the execution of the driver methods.  





   
 
  

