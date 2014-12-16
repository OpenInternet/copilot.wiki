The co-pilot is a network deep-packet-inspection and manipulation tool. This tool needs to be a self-contained device running software that is light weight and low cost with as low-overhead as possible.

### light weight & low cost:

The specifications of this tool require that it be a self-contained, small, device. We also need to make a device that a trainer can purchase for a reasonable amount of money. These requirements mean that we need to build a tool that is as streamlined as possible. Traffic monitoring and filtering is memory intensive work and as such those components should be re-used from low-level libraries that have had extensive fine tuning. Using existing fine-tuned libraries will allow us to get a working implementation running on smaller, cheaper hardware.

### low-overhead: 

Building off of existing open-source tools will allow us to promote longevity of the tool. Using well known stable open-source tools will allow us to spend more time making the tool useful. By offloading the core functionality to open-source industry standards we will reduce the research and core-dev time of our staff allowing us to spend more money in this line on items outside of  personnel.