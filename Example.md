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


# Output

After translating the Input, the result can be opened using WOLFGANG. The resulting Petri Net looks like this:
![model1](https://user-images.githubusercontent.com/32839252/59163284-272c0280-8aff-11e9-8d59-244ef001cdba.PNG)

This modell and it's understandabillity can be improved by adjusting the position of places and transitions manually. The Prototype is not able yet to display Fragments and Data Objects States in the right order. It just displays fragments logically as groups and places on the right.
Also not implemented yet are the creation of initial marks. They have to be set manually.

The result of manual adjustments can look like this. This however does not change the logic and execution order.
![model2](https://user-images.githubusercontent.com/32839252/59163335-02845a80-8b00-11e9-812b-aef6e84d5143.PNG)

The resulting model is executable, by firing the transitions manually.