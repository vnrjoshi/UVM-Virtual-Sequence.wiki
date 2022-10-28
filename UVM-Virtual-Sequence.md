# **UVM Virtual Sequence**
A virtual sequencer is used in the stimulus generation process to allow a single sequence to control activity via several agents.  
* It is not attached to any driver.  
* Does not process items itself.
* Has references to multiple sequencers in an agent env.  

Virtual sequence invokes sequences only on virtual sequencer
* Can also work as stand alone.  

virtual sequence is usually executed on the virtual sequencer which has handles to real sequencers. It is recommended to use a virtual sequencer if you have multiple agents and stimulus coordination is required.  
  
* **Why are the virtual_sequence and virtual_sequencer named virtual?**

System Verilog has virtual methods, virtual interfaces, and virtual classes. “virtual” keyword is common in all of them. But, virtual_sequence and virtual_sequencer do not require any virtual keyword. UVM does not have uvm_virtual_sequence and uvm_virtual_sequencer as base classes. A virtual sequence is derived from uvm_sequence. A virtual_sequencer is derived from uvm_sequencer as a base class.

Virtual sequencer controls other sequencers. It is not attached to any driver and can not process any sequence_items too. Hence, it is named virtual. 

* **Difference between a virtual sequence and a virtual sequencer:**

![uvm drawio (3)](https://user-images.githubusercontent.com/113421192/198202555-b729bc3b-101a-4a86-af72-91faba57906e.png)  
                      
  
![uvm drawio (2)](https://user-images.githubusercontent.com/113421192/198202355-6ca3ce04-c0bc-4c1a-9b30-7f7b1b091d8e.png)  



* **Why do we need a virtual sequence?**  

Most UVM test benches are composed of reusable verification components unless we are working on block-level verification of a simple protocol. Let us consider a scenario of verifying a simple protocol; In this case, we can use just one sequencer to send the stimulus to the driver. The top-level test will use this sequencer to process the sequences. Here we may not need a virtual sequence (or a virtual sequencer). But when we are trying to integrate this IP into our SOC (or top-level block), we surely want to consider reusing our testbench components, which have been used to verify these blocks. Let us consider a simple case where we are integrating two such blocks: two sequencers driving these two blocks. From the top-level test, we will need a way to control these two sequencers.
So, this can be achieved by using a virtual sequencer and virtual sequences. Another way of doing it is to call the sequence’s start method explicitly from the top-level test by passing the sequencer to the start method.  

  




![uvmzz drawio (1)](https://user-images.githubusercontent.com/113421192/198685133-44b3d1d2-2c82-477f-a7a3-87604eb4f38b.png)  

The environment contains agent and, the test contains environment and also sequence, since now we need to make use of the virtual sequence and virtual sequencer, there will be some changes in the environment and test structure.  
Earlier the environment used to contain agents now along with agents it contains additional component like virtual sequencer.  
Basically virtual sequencer is a container that contains pointers for all the physical sequencers, so as shown in the above diagram in our environment there are two physical sequencers that is Seqr_A and Seqr_B. 

Even in the test also we have a new object called virtual sequence, earlier test used to contain direct instances for sequence, but now test contains virtual sequence and virtual sequence contains several sequences and virtual sequencer. We are going to declare the instances of sequence along with instances of physical sequencer handles, so since above show diagram contains two sequencer, even our virtual sequence will also contain handles for those two sequencers along with that the virtual sequence will also contain virtual sequencer.  

* **Examples:**  

Without virtual sequence and virtual sequencer.  

With virtual sequence and without a virtual sequencer

  
 

