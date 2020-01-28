
<img width="320" alt="image" src="https://user-images.githubusercontent.com/60349578/73253946-c7818500-41bd-11ea-9031-ecfe59e45b8a.png">

A fundamental and simplified model of the reference architecture is the five layers concept. 

The underlying Perception Layer is collecting and identifying information from different objects via sensor devices, like RFID or barcode, which depend on the application requirement. Afterwards the gathered data is then transferred to the network layer for secure data transmission to the information processing system. In the presented case the Perception Layer consists of the Amazon Echo Dot in Iteration I and the Face Recognition in Iteration II.

The Network layer ensures the secure transmission of information from the sensor devices to the information processing system. The transmission medium can be either wired or wireless, depending on the sensor device. The beverage requests are forwarded via Wifi to the Middleware.

The collected data is stored and processed by the Middleware layer. Regarding Kim, this is done by cloud services.

The Application layer manages the applications based on the collected data through the middleware layer. In addition, this data is processed graphically. Looking at our case, the collected data and defined business rules are processed and visualized. 

Within the Business layer, the required IoT system with applications and services is defined based on the business model. In the case, KIM visual preparations of the user preferences are created. 
