In `TLM Put`, we have seen the scenario, where data sent to the consumer is executed using the `put()` method. Let us consider the case where there are two producers A and B connected to consumer export. Then, any data object sent by either producer A or producer B will be received by the consumer and operated upon by the same `put()` method. If there's a need to be able to process them separately, you would need to have two separate `put()` methods.  

![TLM1 drawio](https://user-images.githubusercontent.com/113421192/200131612-6642316e-ce45-4414-93c4-58230b88e230.png)  

UVM provides us with the `uvm_*_put_imp_decl ()` macro to deal with cases when the producer needs to provide two put implementation ports. `uvm_put_imp_decl()` should be outside the class.

![TLM1 drawio (2)](https://user-images.githubusercontent.com/113421192/200131828-ff8a5081-dbdb-429c-8683-f107fb8ae937.png)  

    `uvm_put_imp_decl (_1)
    `uvm_put_imp_decl (_2)

     class consumer #() extends uvm_component
      uvm_put_imp_1 (packet, consumer) put_imp1;
      uvm_put_imp_2(packet, consumer) put_imp2;

     function void put_1(packet pkt);
      //puts coming from put_imp1
      endfunction
 
     function void put_2(packet pkt);
      //puts coming from put_imp2
     endfunction

     endclass
  
  
