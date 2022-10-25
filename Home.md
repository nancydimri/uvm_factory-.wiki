The factory can replace a component type within the component hierarchy without changing any other component in the hierarchy.

## Factory Override  
![factory_override](https://user-images.githubusercontent.com/110443268/197774282-162950e0-37dc-4e22-9262-f928b7f93fbf.png)


Factory override means to override the base class with the child class. Factory overriding helps exchange the test bench's behaviour by substituting one class for another when it is constructed without having to edit or recompile the test bench code.   
Using the polymorphism concept, the factory override mechanism returns a derived type handle using a base type handle. This means when the create method is being called for the base class type, uvm_factory will return a pointer to an object of a derived class type.
  
 Note: The factory override ways are applicable for both uvm components and uvm objects.  
There are two ways to override the factory -  
**1. Global Override**    
**2. Instance Override**   
 
### 1.Type Override  
In a global override, a substitute component class type is created instead of an original component class in the testbench hierarchy. It applies to all instances of that component type. (It means the changes done by type override are reflected for the entires testbench)  
There are two methods for global override -   
**1.set_type_ovrrride_by_type**  
**Syntax**  
`set_type_override_by_type(original_type::get_type(),substitute_type::get_type(),replace=1);`      
  `//replace =1 is the default value`  

The below example shows, how to use the set_type_override_by_type method   
**Code Snap**

**2.set_type_override_by_name**  
**Syntax**  
` set_type_override_by_name (string original_type_name,
                                         string override_type_name,
                                         bit replace = 1)`  
The below example shows the proper usage of set_type_override_by_name.   
 **Code Snap**  

### 2. Instance Override  
Instance override does override only specified positions in the uvm component hierarchy.  
There are two methods of instance override.  
**1.set_inst_override_by_type**  
**Syntax**  
`set_inst_override_by_type (uvm_object_wrapper original_type,uvm_object_wrapper override_type string full_inst_path);`  
Below example for set_inst_override_by_type.  
**Code Snap**  

                                      
                                 



  
**2. set_inst_override_by_name**  
**Syntax**  
`set_inst_override_by_name (string original_type_name,string override_type_name,string full_inst_path);  `  

Below example for the set_inst_override_by_name.  

**Code**                                         

                                         
 