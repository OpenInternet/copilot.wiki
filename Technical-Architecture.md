This is a rough mock-up of a proposed technical implementation plan for this tool.

  * Requirements

The co-pilot is a network deep-packet-inspection and manipulation tool. This tool needs to be a self-contained device running software that is light weight and low cost with as low-overhead as possible.

*light weight & low cost:* The specifications of this tool require that it be a self-contained, small, device. We also need to make a device that a trainer can purchase for a reasonable amount of money. These requirements mean that we need to build a tool that is as streamlined as possible. Traffic monitoring and filtering is memory intensive work and as such those components should be re-used from low-level libraries that have had extensive fine tuning. Using existing fine-tuned libraries will allow us to get a working implementation running on smaller, cheaper hardware.

*low-overhead:* Building off of existing open-source tools will allow us to promote longevity of the tool. Using well known stable open-source tools will allow us to spend more time making the tool useful. By offloading the core functionality to open-source industry standards we will reduce the research and core-dev time of our staff allowing us to spend more money in this line on items outside of  personnel.

  * Core Components

The Co-Pilot includes the following components.

    * Access Point

The co-pilot needs to be easy for many trainees to use. As such, we have decided that the co-pilot should put out a wireless access point for students to connect to.

    * Configuration Interface

The co-pilot will have a password protected administrative interface that will allow a trainer to customize the type of censorship that they are running on the device.

    * DPI

The co-pilot needs to be able to conduct various levels of deep packet inspection in order to simulate a variety of hostile digital environments.

    * Responses

The co-pilot needs a range of digital censorship capabilities to easily show the impact of censorship.

    * Visualization

Ideally, the co-pilot should have a set of simple visualizations of the current network traffic and censorship occurring to allow trainers to provide multiple avenues of feedback.

  * Networking Back-end Implementation

The networking back-end consists of the following components.

    * [nDPI](http://www.ntop.org/products/ndpi/):

The open source deep packet inspection (DPI) standard used to be OpenDPI. Sadly, that project was [discontinued]((http://lastsummer.de/bye-bye-opendpi/). Luckily, since then another project has taken its place. [nDPI](http://www.ntop.org/products/ndpi/) is a open-source deep packet inspection library that identifies a wide range of protocols (including Tor, Skype, IPSEC, SSL, SSH, OpenVPN, FaceBook, Twitter, DropBox, Gmail, YouTube, NetFlix, IRC, World of Warcraft, etc, etc, etc.) This library will act as our core DPI implementation.

    * [netfilter](http://www.netfilter.org/)

Netfilter is the core packet-filtering framework inside of linux. It is a set of kernal level software that controls network monitoring, filtering, and mangling. Netfilter also has a plug-in system which allows for greater network manipulation than the default settings. There currently exists a [nDPI netfilter extension](https://github.com/lefoyer/ndpi-netfilter) that we will be using to add DPI capabilities into the co-pilot networking stack. Within the core netfilter library are a majority (if not all) the possible "Responses" that we aim to create (throttling, blocking, spoofing, etc.)

    * [iptables](http://www.netfilter.org/projects/iptables/index.html)

Contained within netfilter is the [iptables](http://www.netfilter.org/projects/iptables/index.html) user-space firewall and packet filtering command line program. This tool allows /easy/ configurations of packet filtering rulesets. This tool provides us with a configuration tool that is /understood/ by network administrators everywhere. This well known configuration interface will allow for outside developers, administrators, IT people, and curious techies to quickly add to the project without having to learn a new software stack.
 
  * TODO Wireless Access Point Implementation

TODO 

  * Front-End Implementation

    * [ntopng](http://www.ntop.org/products/ntop/)

ntopng is a network traffic interface that shows network usage. It has built in compatibility with nDPI and will allow us to easily show a variety of networking conditions.

    * TODO Configuration Interface

We should build a simple in-house configuration interface for trainers that builds off of ntopng.