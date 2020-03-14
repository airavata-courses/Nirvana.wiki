# Follow the following steps to create an instance from scratch on IU jetstream using the openstack API

1. Login to Openstack Api via browser using your TACC credentials

2. Login to Horizon:
IU: https://iu.jetstream-cloud.org/dashboard
TACC: https://tacc.jetstream-cloud.org/dashboard
Domain: TACC
User Name: your TACC username
Password: your TACC password

3. Click on Project → Network → Network Topology → +Create Network

4. Enter a network name, for example, username_net.
After giving it a descriptive name, press the blue NEXT button.
Enter a subnet name, e.g. username_subnet, and a network address, e.g. 10.1.1.0/24, and a gateway address, e.g. 10.1.1.1
This should be a non-routable subnet. You can use 10.0.0.0 - 10.255.255.255, 172.16.0.0 - 172.31.255.255, 192.168.0.0 - 192.168.255.255.
If you're not sure what to choose, you can go with 10.1.1.0/24 → this will give you 255 available addresses in the 10.1.1.0 domain.
If you choose 10.1.1.0/24 you can then set the gateway address to be 10.1.1.1 
Then press the blue NEXT button.
Click Create to create the new network.

5. Click on +Create Router.  
Enter a router name, e.g. username_router, under the External Network dropdown, select public, then click Create Router.
Click on the router you just created then +Add Interface.

6. Create a key pair in the key pair column on the left hand side. Download the .pem file and we will be using this to ssh the instance.

7. Next is to create an instance, to create the instance click on create instance, Select a JS-API Ubuntu Image, Select m2.medium flavor machine with 16 Gigs of RAM, and attach it to the network that you created in the previous steps.

8. Allocate a public floating IP address to the instance from the pool of your network.

9. login in to your instance using the following command:
ssh -i <path_to_file>.pem ubuntu@<floating_ip>
