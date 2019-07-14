# Name:Praveen Poluri
# Class Id:14

## Federated learning with a Trusted Aggregator:
### Here we are choosing a neutral third party to perform the aggregation

#### In step1 we are creating worker nodes and third party secure worker.

![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/1_Creating_Worker.PNG)
#### Sending toy dataset to worker nodes:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/2_Creating_Toy_Data.PNG)

#### Training Bob and alice with Model:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/3_Train_Bob_Alice.PNG)

#### Sending model to secure Worker and averaging the models:

![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/4_Send_To_Secure_worker.PNG)

#### Predicting Loss:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/5_Loss_Pred.PNG)

### Additive Secret Sharing using Cryptography:
### Using multiple parties to aggregate gradients

#### assigning x with some value and sharing it between Alice and Bob:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/2_1_Creating_Shares.PNG)
#### Possible Decryption:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/2_2_Data_Leakage_Fix.PNG)

## Project:Methods to encrypt, Decrypt and Add:

![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/P1_1.PNG)

## Using Fixed Precision for shares to encrypt:

![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/p2_1.PNG)

## Secret Sharing with Fixed precision in Pysyft:

![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/p2_3_Multiple_run_notice_Changes.PNG)

## Additive Sharing Encryption with 4 members:

### Creating workers,Models and loading workers with models:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/p3_1_Create.PNG)

### Fixing Precision for workers:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/p3_2_Fixing_Precisisons.PNG)

### Final Aggregated Model:
![](https://github.com/praveenpoluri/CS5590-0004/blob/master/source/icp8%20source/p3_3_Final_Aggr_Model.PNG)



