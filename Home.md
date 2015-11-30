
## Auto-Scale Wiki
The auto-scale mechanism can be performed by the following steps

**1.** Deploy UniMon to monitor all VMs on clouds.

**2.** Activate the web server that will show graphs of the monitoring data in real-time by the following command:
>        $ ./web.sh

**3.** Deploy the controller for vertical scaling by accessing the Monitor VM, opening a new terminal and putting the following commands:

>        $ python monitoring_scaling.py 

**4.** To access the monitoring web interface, using a browser connect to http://IP:6868. The scaling decision is performed based on the average CPU utilization, so the memory quota value will not be described on the web interface. 

![Web interface](https://github.com/leads-project/auto-scale/blob/master/screenshot/webpage.png)

To change the threshold, click Setting on the web interface:

![Threshold configuration](https://github.com/leads-project/auto-scale/blob/master/screenshot/setcputhresholdandscaling.png)

**5.** If the average CPU utilization exceeds the threshold, on the terminal in **step 3** will show a message:

> //Start for Vertical scaling//

> //Adding CPU quota ...//

![scaling point](https://github.com/leads-project/auto-scale/blob/master/screenshot/scalingpoint.png)

