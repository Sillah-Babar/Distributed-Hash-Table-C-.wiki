# Circular Distributed Hash Table in C++:

***

# Implementation:

## Properties of Ring DHT
*  Ring DHT uses 160-bit circular identifier space using SHA-1. Figure 3 shows only a 4-bit identifier space to simplify the explanation.
*  Randomly chosen identifiers (ids in short) are assigned to machines (also called nodes in the
  following): H(Node Address)  Node Id or Machine ID
  Figure 3 shows 5 machines with ids 1, 4, 7, 12 and 15.
*  Randomly chosen identifiers are assigned to data, i.e. (key, value) pairs: H(key)  Data Id
*  Data with identifier e is stored on the node/machine with the smallest identifier p ≥ e. This
  node/machine is called successor of e, denoted as succ(e). For example, Figure 3 depicts that
  machine with id 12 is responsible for storing the data with ids 8,9,10,11 and 12, because all these
  ids are less than or equal to the id of machine 12. The data with all these ids might not be available
  for storage but if such a data arrives this machine, i.e., machine with id 12, will be used for the
  storage. Likewise, machine with id 4 is responsible for storing data with ids 2, 3 and 4 (if
  available). 
* Each machine stores the data in the form of an AVL tree. Kindly note that the example in Figure 3
 is very simplistic, however, in reality a machine might be required to store millions of keys, value
 pairs. Once the machine (on which a data is stored) is identified, AVL tree searching can be used to
retrieve the actual data. 
![dht](https://user-images.githubusercontent.com/90323797/189929731-b8df6712-9de1-432e-ae1d-a7a73ff77185.jpg)
