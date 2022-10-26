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
  
  

   
 
  

