## Jmeter Load Testing results 

When the number of threads to ramp us seconds is 80 to 10, that is when there are 80 threads for every 10 seconds, the results have been captured.

<img src="https://user-images.githubusercontent.com/47019410/115315382-317ca600-a145-11eb-9a88-2c6dc46adcac.png" width="400">

### Results in Table 

![alt text](https://user-images.githubusercontent.com/47019410/115315404-3fcac200-a145-11eb-9852-9b6dacbaaf8b.png)

To increase the load,the results have also been captured for a test suit with 500 threads for every 10 seconds.

<img src="https://user-images.githubusercontent.com/47019410/115315152-bc10d580-a144-11eb-8cfd-eba3f76be4a6.png" width="400">

### Results in Table 

![alt text](https://user-images.githubusercontent.com/47019410/115315185-cc28b500-a144-11eb-8029-dcc4e1ca583f.png)

## Jmeter Stress Testing results 

We have tested Swishh with various number of threads (users) in order to understand its behavior under diverse loads, in curiosity to determine if the application is capable of handling huge number of end users, all at once. This ensures that if there are any bugs or any bottlenecks, they can resolved before actually delivering the application in production. Thus generated results, i.e., the response time for every request, have then been drawn into graphs.

### Number of users = 1000

![alt text](https://user-images.githubusercontent.com/47019410/115296747-56fbb680-a129-11eb-970b-62fe9bea8866.png)

### Number of users = 10000

![alt text](https://user-images.githubusercontent.com/47019410/115296873-84486480-a129-11eb-8072-543019bcf548.png)


### Observations:
* When the response time of the HTTP request calls is collected over a hundred users, it can be noticed that apart from a couple, there is almost a uniform response time for the HTTP Request. On the other hand, when the number of users is 10000, the response time is not consistent, it increases and suddenly drops. This can also imply that when the number of users is incredibly high, there could be very few requests that might possess delayed response. 
* When the number of samples reach in the range 2700-2800 and the number of threads per second is 2500, the tests are ceasing to run. This can be understood as the maximum capacity of the distributed systems.(GUI Mode)

<img src="https://user-images.githubusercontent.com/47019410/115318595-08abdf00-a14c-11eb-9b20-d3f8129808f6.png" width="400">

This is a capture of the successful results for 2500 threads per second. When this number is increased, the systems fails to run.

* In order to improve the spike testing results, one can choose to perform tests in a non GUI mode from the command line or also minimize the number of listeners to optimize the testing suite.
