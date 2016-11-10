AWS Points
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-ug.pdf

Amazon Elastic Compute Cloud (Amazon EC2) provides scalable computing capacity in the Amazon
Web Services (AWS) cloud.


What is Cloud Computing?

Cloud computing is the on-demand delivery of compute power, database storage, applications, and other IT resources through a cloud services platform via the internet with pay-as-you-go pricing.

With cloud computing, you don’t need to make large upfront investments in hardware and spend a lot of time on the heavy lifting of managing that hardware. Instead, you can provision exactly the right type and size of computing resources you need to power your newest bright idea or operate your IT department. You can access as many resources as you need, almost instantly, and only pay for what you use.

Six Advantages and Benefits of Cloud Computing

**Trade capital expense for variable expense**
Instead of having to invest heavily in data centers and servers before you know how you’re going to use them, you can only pay when you consume computing resources, and only pay for how much you consume.

**Benefit from massive economies of scale**
By using cloud computing, you can achieve a lower variable cost than you can get on your own. Because usage from hundreds of thousands of customers are aggregated in the cloud, providers such as Amazon Web Services can achieve higher economies of scale which translates into lower pay as you go prices.

**Stop guessing capacity**
Eliminate guessing on your infrastructure capacity needs. When you make a capacity decision prior to deploying an application, you often either end up sitting on expensive idle resources or dealing with limited capacity. With cloud computing, these problems go away. You can access as much or as little as you need, and scale up and down as required with only a few minutes notice.

**Increase speed and agility**
In a cloud computing environment, new IT resources are only ever a click away, which means you reduce the time it takes to make those resources available to your developers from weeks to just minutes. This results in a dramatic increase in agility for the organization, since the cost and time it takes to experiment and develop is significantly lower.

**Stop spending money on running and maintaining data centers**
Focus on projects that differentiate your business, not the infrastructure. Cloud computing lets you focus on your own customers, rather than on the heavy lifting of racking, stacking and powering servers.

**Go global in minutes**
Easily deploy your application in multiple regions around the world with just a few clicks. This means you can provide a lower latency and better experience for your customers simply and at minimal cost.

You can use Amazon EC2 to launch as many or as few virtual servers as you need, configure security and networking, and manage storage. Amazon EC2 enables you to scale up or down to handle changes in requirements or spikes in popularity, reducing your need to forecast traffic.

Features of Amazon EC2
Amazon EC2 provides the following features:
* •Virtual computing environments, known as instances
* •Preconfigured templates for your instances, known as Amazon Machine Images (AMIs), that package the bits you need for your server (including the operating system and additional software)
* •Various configurations of CPU, memory, storage, and networking capacity for your instances, known as instance types
* •Secure login information for your instances using key pairs (AWS stores the public key, and you store the private key in a secure place)
* •Storage volumes for temporary data that's deleted when you stop or terminate your instance, known as instance store volumes
* •Persistent(Continous/permanent) storage volumes for your data using Amazon Elastic Block Store (Amazon EBS), known as 
* Amazon EBS volumes
* •Multiple physical locations for your resources, such as instances and Amazon EBS volumes, known as regions  and Availability Zones
* •A firewall that enables you to specify the protocols, ports, and source IP ranges that can reach yourinstances using 
* security groups
* •Static IP addresses for dynamic cloud computing, known as Elastic IP addresses
* •Metadata, known as tags, that you can create and assign to your Amazon EC2 resources
* •Virtual networks you can create that are logically isolated from the rest of the AWS cloud, and thatyou can optionally connect to your own network, known as virtual private clouds (VPCs)