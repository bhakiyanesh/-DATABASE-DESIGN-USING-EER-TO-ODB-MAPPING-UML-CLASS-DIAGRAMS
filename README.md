# -DATABASE-DESIGN-USING-EER-TO-ODB-MAPPING-UML-CLASS-DIAGRAMS
# AIM: 
To Design Database using EER –to – ODB Mapping / UML Class Diagrams. 
# PROCEDURE: 
Mapping an EER Schema to an ODB Schema 

• It is relatively straightforward to design the type declarations of object classes for an ODBMS from 
an EER schema that contains neither categories nor n ary relationships with n > 2. 
 
• However, the operations of classes are not specified in the EER diagram and must be added to the 
class declarations after the structural mapping is completed. 
 
The outline of the mapping from EER to ODL is as follows: 
## Step 1: 

✓ Create an ODL class for each EER entity type or subclass. The type of the ODL class should include 
all the attributes of the EER class. 

✓ Multivalued attributes are typically declared by using the set, bag, or list constructors. If the values 
of the multivalued attribute for an object should be ordered, the list constructor is chosen; if 
duplicates are allowed, the bag constructor should be chosen; otherwise, the set constructor is chosen. 

✓ Composite attributes are mapped into a tuple constructor (by using a struct declaration in ODL). 
 
## Step 2: 

✓ Add relationship properties or reference attributes for each binary relationship into the ODL classes 
that participate in the relationship. These may be created in one or both directions. 

✓ If a binary relationship is represented by references in both directions, declare the references to 
be relationship properties that are inverses of one another, if such a facility exists. 

✓ If a binary relationship is represented by a reference in only one direction, declare the reference 
to be an attribute in the referencing class whose type is the referenced class name. 

✓ Depending on the cardinality ratio of the binary relationship, the relationship properties or reference 
attributes may be single-valued or collection types. They will be single valued for binary 
relationships in the 1:1 or N:1 directions 
 
## Step 3: 
• Include appropriate operations for each class. These are not available from the EER schema and must 
be added to the database design by referring to the original requirements. 

• A constructor method should include PROGRAM code that checks any constraints that must hold 
when a new object is created. 

• A destructor method should check any constraints that may be violated when an object is deleted. 
 
  
 
 
## Step 4: 

• An ODL class that corresponds to a subclass in the EER schema inherits the type and methods of its 
super class in the ODL schema. 
Step 5: 

• Weak entity types can be mapped in the same way as regular entity types. An alternative mapping is 
possible for weak entity types that do not participate in any relationships except their identifying 
relationship 

• These can be mapped as though they were composite multivalued attributes of the owner entity type, 
by using the set < struct < ... >> or list < struct < ... >> constructors. The attributes of the weak entity are 
included in the struct < ... > construct, which corresponds to a tuple constructor. 

## Step 6: 

• Categories (union types) in an EER schema are difficult to map to ODL. It is possible to create a 
mapping similar to the EER-to-relational mapping 

• By declaring a class to represent the category and defining 1:1 relationships between the category and 
each of its super classes. 

## Step 7: 

• An n-ary relationship with degree n > 2 can be mapped into a separate class, with appropriate 
references to each participating class. 

• These references are based on mapping a 1:N relationship from each class that represents a 
participating entity type to the class that represents the n-ary relationship. 

• An M:N binary relationship, especially if it contains relationship attributes, may also use this mapping 
option, if desired. 
• The mapping has been applied to a subset of the UNIVERSITY database schema in the context of the 
ODMG object database standard. The mapped object schema using the ODL notation is shown. 
# EER to ODB mapping diagram: 

<img width="516" height="205" alt="image" src="https://github.com/user-attachments/assets/85d77c94-6250-436a-82b5-4cef29a2ba48" />

# EER (UML Class Diagram):

<img width="505" height="260" alt="image" src="https://github.com/user-attachments/assets/9da6febd-3c85-487b-a639-976c63a4829f" />

# RESULT: 
Thus, Designing Database using EER –to – ODB Mapping / UML Class Diagrams has been 
completed successfully. 
