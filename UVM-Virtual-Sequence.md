A virtual sequence is nothing but a container that begins multiple sequences on different sequencers. Virtual sequencer controls other sequencers and it is not connected to any driver. A virtual sequence is usually executed on the virtual sequencer which has handles to real sequencers. It is recommended to use a virtual sequencer if you have multiple agents and stimulus coordination is required.
  
Virtual sequencer controls other sequencers. It is not attached to any driver and can not process any sequence_items too. Hence, it is named virtual.  

* **Difference between a virtual sequence and a virtual sequencer:**

![uvm drawio](https://user-images.githubusercontent.com/113421192/198197735-00c1bb5b-c49d-41c4-b787-105918ef58a0.png)

![uvm drawio (1)](https://user-images.githubusercontent.com/113421192/198198929-54a579c0-368b-49b4-9dda-b6465f980fc5.png)



* **why do we need a virtual sequence?**  
Most UVM test benches are composed of reusable verification components unless we are working on block-level verification of a simple protocol like MIPI-CSI. Let us consider a scenario of verifying a simple protocol; In this case, we can use just one sequencer to send the stimulus to the driver. The top-level test will use this sequencer to process the sequences. Here we may not need a virtual sequence (or a virtual sequencer). But when we are trying to integrate this IP into our SOC (or top-level block), we surely want to consider reusing our testbench components, which have been used to verify these blocks. Let us consider a simple case where we are integrating two such blocks: two sequencers driving these two blocks. From the top-level test, we will need a way to control these two sequencers.
So, this can be achieved by using a virtual sequencer and virtual sequences. Another way of doing it is to call the sequence’s start method explicitly from the top-level test by passing the sequencer to the start method.  


In UVM, Virtual Sequence can be implemented using 2 approaches.

In the 1st approach, the Virtual Sequence will contain the handles of the Agent’s Sequencers on which the Sub-Sequences are to be executed.
In the 2nd approach, the Virtual Sequence will run on a Virtual Sequencer which is of type uvm_sequencer. In this approach, the Virtual Sequencer will contain the target Agent Sequencer’s handle.