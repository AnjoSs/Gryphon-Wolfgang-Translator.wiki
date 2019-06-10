# Input

As an example we will look at the process of creating an offer for a receiver we want to send a parcel. In the Process a parcel is taken and an offer is created for it. This offer is sent to the receiver. He can accept it, decline it or wait for until a time out occurs. Depending on this decision the parcel has to be removed from a processing batch an a new offer has to be created, or it can be sent as part of the batch to the receiver.

Modelled in Gryphon, the process consists of the following Fragments:

Create Offer
![Create Offer](https://user-images.githubusercontent.com/32839252/59163195-f4353f00-8afd-11e9-85d3-0b4eb07339ac.PNG)

Send Offer
![f2](https://user-images.githubusercontent.com/32839252/59163217-4bd3aa80-8afe-11e9-81e1-652b36d83c97.PNG)

Send Parcel
![f3](https://user-images.githubusercontent.com/32839252/59163230-7c1b4900-8afe-11e9-956f-885314ca5458.PNG)

Removing Parcel
![f4](https://user-images.githubusercontent.com/32839252/59163244-a5d47000-8afe-11e9-9da0-d603ee52bb37.PNG)

# Translation

As an example of translation, we will take a look at the first fragment. The incoming and outgoing data objects will be trnslated beforehand as places. Therefore for the Data Objects "Parcel[new]", "Parcel[rejected]", "Parcel[offered]" and "Offer[offered]" a place allready exists.

### Preconditions
While Parsing the Fragment, the Data Objects "Parcel[new]" and "Parcel[rejected]" will be determined as only incoming, without going out before. Therefore they both are preconditions.
Having the same data class, these two preconditions have to be treated as a logical XOR-Join. A new place and a new transition each have to be created.

The result should look like this:

![f1in](https://user-images.githubusercontent.com/32839252/59183474-62b0e600-8b6c-11e9-964a-13bcc75d23b6.PNG)  

### Postconditions

While Parsing the Fragment, the Data Objects "Parcel[offered]" and "Offer[offered]" will be determined as only outgoing, without coming in afterwards. Therefore they both are postconditions.
Here only an arc from the fragments transition to each place is needed. This should look like this:

![f1out](https://user-images.githubusercontent.com/32839252/59183788-03070a80-8b6d-11e9-8a54-c92f3b972fea.PNG)  


# Output

After translating the Input, the result can be opened using WOLFGANG. The resulting Petri Net looks like this:
![model1](https://user-images.githubusercontent.com/32839252/59163284-272c0280-8aff-11e9-8d59-244ef001cdba.PNG)  

This modell and it's understandabillity can be improved by adjusting the position of places and transitions manually. The Prototype is not able yet to display Fragments and Data Objects States in the right order. It just displays fragments logically as groups and places on the right.
Also not implemented yet are the creation of initial marks. They have to be set manually.

The result of manual adjustments can look like this. This however does not change the logic and execution order.
![model2](https://user-images.githubusercontent.com/32839252/59163335-02845a80-8b00-11e9-812b-aef6e84d5143.PNG)  


# Execution
The resulting model is executable, by firing the transitions manually.

The first enabled transitioin is "CreateOffer". The pre transition from "t1" to the XOR-Join has to be fired manually.

![ex1](https://user-images.githubusercontent.com/32839252/59184471-7cebc380-8b6e-11e9-9f80-a0c88793a464.PNG)  


Afterwards the Fragment "Send Offer" can fire.

![ex2](https://user-images.githubusercontent.com/32839252/59184481-837a3b00-8b6e-11e9-9382-ba5d7e96cb8c.PNG)  


This results in the creation of tokens in "Parcel[offered]" and "Offer[offered]". Now the Fragment "Send Offer" is enabled.

![ex3](https://user-images.githubusercontent.com/32839252/59184486-86752b80-8b6e-11e9-8759-e5e54edafd7b.PNG)  


After firing the fragment, the output has to be determined manually by firing one of the post transitions.

![ex4](https://user-images.githubusercontent.com/32839252/59184489-87a65880-8b6e-11e9-8372-b3085a34dc05.PNG)  


Here we want to decline the offer. Now we have one token enabling the XOR Join for the preconditions of the next fragment.

![ex5](https://user-images.githubusercontent.com/32839252/59184491-88d78580-8b6e-11e9-8bbb-be5f5acde41a.PNG)  


Together with the precondition "Parcel[offered]" the fragment "Remove Parcel" can fire. 

![ex6](https://user-images.githubusercontent.com/32839252/59184492-8aa14900-8b6e-11e9-809f-1f63e0da08e6.PNG)  


This creates a token on "Parcel[declined]" and the process can start again at the first fragment and we can proceed like in the beginning

![ex7](https://user-images.githubusercontent.com/32839252/59184498-8bd27600-8b6e-11e9-882c-5c608f062753.PNG)  



Taken the output of the fragment "Send Offer" from earlier was to accept the offer, the fragment "Send Parcel" would be enabled.

![ex8](https://user-images.githubusercontent.com/32839252/59184506-8e34d000-8b6e-11e9-8c05-c786ca0c8f42.PNG)  


After firing "Send Parcel", the place "Parcel[sent]" has a token. This is the final place and the process is terminated.

![ex9](https://user-images.githubusercontent.com/32839252/59184509-90972a00-8b6e-11e9-86ba-3ef4121ae1e5.PNG)  

