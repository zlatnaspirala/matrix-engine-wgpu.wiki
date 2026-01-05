# Tutorial for slot mashine with compact/single wheel x3


 - Use wheel (.obj)  with 12 sides.

## Part 1

Creating small bloom effect
Set initially slot status = "free" - I mean Free to play.
 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bfac0ee4-038b-463c-9511-1671322b8286" />


## Part 2

Small setup of Light

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9149ba53-a6df-4ed4-986b-202a2762cd08" />


## Part 3

Setup floor textures

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/adce195e-ef11-43b7-91ae-d507cfdd0d1e" />


## Part 4

Setup wheel textures

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d81b0be5-814c-439b-8a9a-8995dff48698" />


### Note 
 This part ends in exec order context but we have node "On Ray Hit".
 Please don't connect this node direct with "get sub object" make fix with PRINT node.
 "Get Sub Object" is aggressive node he will create dimanic pins for whole sceneObject we dont need that in this moment.
 

## Part 5

Here we are using `MATH COMPARE` Nodes within "Object" type of pins. 
This works only for "A == B" and "A != B" ! others compare nodes works only on numbers.
It is good to have exception for equal operation and make easy check objects.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/316678f7-249b-4195-9b23-ba12a7c2bcaa" />


## Part 6

Just ask for slot status and set status to "used".

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/39e277ab-4bc7-4f3a-aa26-c8d2dbfa2a7d" />


## Part 7

Set initially small contra spin .

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9a0c39cb-962c-4e0d-ab81-6236643b7710" />


## Part 8 


After contra spin make after 1 secound real spin 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3c82f6ca-93a3-4d8b-b61c-8841f8c3eaa1" />







