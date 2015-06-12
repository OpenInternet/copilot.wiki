## Needs Assessment Survey

### Introduction 

The  Co‐Pilot team conducted an initial needs assessment to ensure the prototype addresses the core issues  digital security trainers face in the field. The survey was sent to 30 members of the digital security  training community and 20 responses were received. **[The full text of the needs assessment survey can be downloaded here.](https://raw.github.com/wiki/openinternet/co-pilot/docs/co-pilot_needs_assessment_survey.pdf)**
 
The main goals of the survey were two‐fold: 
  1. to better understand the current environment trainers work in with their participants; 
  2. to collect and receive feedback from trainers regarding what they would like to see in a training aid such as Co‐Pilot. 
 
The  feedback  collected from the training community  will directly  impact  the  design  and creation of  the Co‐Pilot. The initial questions in the survey not only provided background information for the Co‐Pilot project, but also gave the developer valuable information in the back‐end infrastructure design.  The information also provided an overview of the current training environment and highlighted specific issues trainers face in the field. 

### Overview of Main Findings	
 
The trainers who completed the survey had a variety of important features for Co‐Pilot, but two 
themes stood out.  Co‐Pilot must be.... 
 
#### Easy to setup and use. 

When asked what would cause a trainer to use, or not use a tool like co‐pilot the 
majority wrote that "ease of setup and use" was critical. 
 
#### Configurable to a variety of different environments. 

Trainers want to be able to create,  and switch between, custom censorship 
environments. 

### High level overview of the results.

#### Trainer Interface Features 
 
* Quick & Easy Setup Interface 
* Censorship Profile Sharing 

#### Censorship  Features 

* Configurable to a variety of different environments 
* Domain name system (DNS) filtering and redirection 
* Uniform Resource Locator filtering 

#### Hardware Considerations 

* Open‐Source 
* Sub 100$ device 
* Not Suspicious Looking 
* Pocket Sized 
* Light Weight

## Interviews


## Think Aloud Testing of Wire-frames

For in-depth outputs of the think-aloud testing process you can [read the issue exploring the direct outcomes of this process](https://github.com/OpenInternet/co-pilot/issues/33).

### General Takeaways

* any time there is a change to a password, access point name, rule, or profile - there must be a confirmation that the changes have been saved
* disclaimers should be added (specifically regarding any traces of Co-Pilot that may be left behind for both the trainer and trainee)
* set-up trainer password, access point name and password first; then tutorial on how to create a rule and profile
* ensure both arrows and numbers in the tutorial can navigate the user back-and-forth


## Technical Requirements

The co-pilot is a network deep-packet-inspection and manipulation tool. This tool needs to be a self-contained device running software that is light weight and low cost with as low-overhead as possible.

### light weight & low cost:

The specifications of this tool require that it be a self-contained, small, device. We also need to make a device that a trainer can purchase for a reasonable amount of money. These requirements mean that we need to build a tool that is as streamlined as possible. Traffic monitoring and filtering is memory intensive work and as such those components should be re-used from low-level libraries that have had extensive fine tuning. Using existing fine-tuned libraries will allow us to get a working implementation running on smaller, cheaper hardware.

### low-overhead: 

Building off of existing open-source tools will allow us to promote longevity of the tool. Using well known stable open-source tools will allow us to spend more time making the tool useful. By offloading the core functionality to open-source industry standards we will reduce the research and core-dev time of our staff allowing us to spend more money in this line on items outside of  personnel.