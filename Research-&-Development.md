**Table of Contents**

[1. Acknowledgements](#1.-Acknowledgements)

[2. About Internews](#2.-About-Internews)

[3. Executive Summary](#3.-Executive-Summary)

[3.1. Findings](#3.1.-Findings)

[3.2. Limitations](#3.2.-Limitations)

[3.3. Recommendations](#3.3.-Recommendations)

[4. Research Approach](#4.-Research-Approach)

[5. Major Findings](#5.-Major-Findings)

[5.1. Adoption: Making Co-Pilot valuable to the trainer community](#5.1.-Adoption:-Making-Co-Pilot-valuable-to-the-trainer-community)

[5.2. Adaptation: Ensuring the growth and long-term stability of Co-Pilot](#5.2.-Adaptation:-Ensuring-the-growth-and-long-term-stability-of-Co-Pilot)

[6. Limitations](#6.-Limitations)

[6.1. Duty of Care: Simulating hostile environments without causing trauma](#6.1.-Duty-of-Care:-Simulating-hostile-environments-without-causing-trauma)

[7. Recommendations](#7.-Recommendations)

[7.1. Simulations: The creation and sharing of accurate reproductions of regional censorship](#7.1.-Simulations:-The-creation-and-sharing-of-accurate-reproductions-of-regional-censorship)

[7.2. Context Appropriate: Supporting the diversity of training environments](#7.2.-Context-Appropriate:-Supporting-the-diversity-of-training-environments)

[7.3. Documentation: Removing trainer uncertainty](#7.3.-Documentation:-Removing-trainer-uncertainty)

[8. Conclusion](#8.-Conclusion)

# 1. Acknowledgements

The Co-Pilot project was made possible through funding from the Knight Foundation, and continuous support and cooperation of Chris Barr and Nina Zenni.

Co-Pilot is a product of Internews' Internet and Communications Technology (ICT) program. Co-Pilot was designed by Seamus Tuohy (Sr.  Technologist and Risk Advisor, ICT Programs) and Megan DeBlois (Program Coordinator, ICT Training Programs). Research implementation was led by Megan DeBlois. Technical development was led by Seamus Tuohy.

We are indebted to the trainers and developers who volunteered their deep knowledge and critical feedback during the research phases of the project. For privacy reasons, we will not list all of your here. A special thanks to Internews' Nick Sera-Leyva for his insights as a trainer and his support with the trainer community

We would also like to acknowledge the Internews management team, and specifically Jon Camfield for his technical review and inputs during the peer review processes, and his deep commitment during the development phase of the project.

# 2. About Internews

Internews is an international nonprofit organization whose mission is to empower local media worldwide to give people the news and information they need, the ability to connect and the means to make their voices heard. Formed in 1982, Internews has worked in more than 90 countries, and currently has offices in Africa, Asia, Europe, the Middle East, Latin America and North America. With global expertise and reach, Internews trains media professionals and civil society, introduces innovative media solutions, increases coverage of vital issues and helps establish policies needed for open access to information.

Internews is a pioneer in developing and enhancing information security tools and practices, increasing the use of circumvention and mobile technologies, and improving secure communication channels to ensure journalists, civil society and human rights defenders have access to independent information. Internews has a robust physical and digital security program with staff who provide extensive support on-the-ground and remotely. The program has managed the development, deployment, and scaling of several new circumvention tools (Tor, Psiphon, Lantern), secure mobile technologies (Orweb, Orbot, ChatSecure), and a wealth of resources (LevelUp, SaferJourno, and SAFETAG) to enable and empower individuals and organizations to better identify and resolve their digital vulnerabilities more effectively.

# 3. Executive Summary

Over the first six months of 2015, Internews' ICT programs, with support from a Knight Prototype Fund Grant, developed Co-Pilot; an open source tool that enables a digital security trainer to simulate hostile digital environments.

**Problem:** The production of high-quality, effective materials for digital security trainings require significant insight, craftsmanship, testing, iteration, and — crucial to its adoption - support and buy-in from the wider training community. Experienced digital security trainers are very discerning about the materials they use to supplement their trainings, and their acceptance of materials will in turn set norms for novice trainers as they join the community.

**Objective:** Taking this into consideration, the Co-Pilot team adopted a human-centered design approach to develop this tool, engaging digital security trainers in identifying the requirements and barriers that Co-Pilot needed to address in order to be adopted in this community. The outcome of this process was to develop a cross platform tool for embedded devices that would act as both a wireless hotspot for participants as well as a censorship system.

This process resulted in the successful development of the Co-Pilot tool, which has the following features:

-   A wireless hotspot that allows trainers to provide a safe environment for participants to explore censorship.

-   Easy-to-use interfaces that allows trainers to have fine-grained control of censorship environments.

-   Pre-loaded [DNS](https://www.youtube.com/watch?v=2ZUxoi7YNgs) censorship plugins for [DNS Blocking and Redirection](https://www.youtube.com/watch?v=4WyVqHVyN5E).

-   A plugin system that allows developers to easily add new censorship and surveillance functionality.

-   Support for three [embedded hardware platforms for under $100 USD.](https://github.com/OpenInternet/co-pilot/wiki/Supported-Devices)

This report summarizes the major findings, limitations, and future recommendations that were derived from the human-centered research & design process of Co-Pilot.

## 3.1. Findings

-   ****Adoption:**** Making Co-Pilot valuable to the trainer community

-   ****Adaption:**** Ensuring the growth and long-term stability of Co-Pilot

## 3.2. Limitations

-   ****Duty of Care:**** Simulating hostile environments without causing trauma

## 3.3. Recommendations

-   ****Simulations:**** The creation and sharing of accurate reproductions of regional censorship

-   ****Context Appropriate:**** Supporting the diversity of training environments

-   ****Documentation:**** Removing trainer uncertainty

# 4. Research Approach

The Co-Pilot team determined that an initial needs assessment was a necessary first step in order to ensure that the Co-Pilot prototype addressed the core issues digital security trainers face in the field. The main goals of the initial needs assessment were two-fold:

-   to better understand the current environment trainers work in; and
-   to collect and receive feedback from trainers regarding what they would like to see in a training aid (such as Co-Pilot.)

![design](https://raw.github.com/wiki/openinternet/co-pilot/images/IN-Design.png)

Internews has developed its [own research design methodology](http://design.internews.org/design-research-101/) through its experience in media development in partnership with Reboot, conducting research in different types of information and media ecosystems in Pakistan. The project produced a highly useful practitioner’s guide to research, laying out a clear and cohesive methodology and approach. The team repurposed this comprehensive methodology, and applied it as the development and design framework for Co-Pilot. To ensure that Co-Pilot meet the needs of the digital security trainer community, the first task that the Co-Pilot team took on was to conduct research to better understand the current training environment, trainer needs, what caused trainers to adopt or reject new methods, materials, and tools, and to identify high-need topics to guide Co-Pilot development. The core of this work was done through desk research, surveys, interviews, and user testing using wireframes while informal research continued throughout the entire process. The team’s deep networks in the digital security community were very useful in having the availability and willing participation of a trusted network of experienced digital security trainers to complete surveys, participate in interviews, and explore the interface. The Co-Pilot team's attendance at trainer and developer events also allowed for invaluable face-to-face access to parts of the community around the world that the team could not otherwise afford to meet with in person.

![project approach](https://raw.github.com/wiki/openinternet/co-pilot/images/project_approach.png)

(https://raw.github.com/wiki/openinternet/co-pilot/images/research.png) The Co-Pilot team conducted desk research on the technical feasibility and exiting training tool landscape. This desk research continued throughout all research phases to supplement information gained in other phases.

![survey](https://raw.github.com/wiki/openinternet/co-pilot/images/survey.png) The Co‐Pilot team conducted an initial needs assessment survey to ensure the prototype addresses the core issues digital security trainers face in the field. The initial survey was sent out to 30 members of the digital security community, with the vast majority training regularly, and received 20 responses. Trainer selection was largely done based on the trainer’s experience in the space and knowledge on the topics.

![interview](https://raw.github.com/wiki/openinternet/co-pilot/images/interview.png) Out of the 20 survey responses received, all agreed to follow-up interviews. The team conducted 4 in-depth participatory ideation interviews with technologists and trainers that had identified either unique possible use-cases or key barriers to trainer adoption during the survey phase.

![synthesis](https://raw.github.com/wiki/openinternet/co-pilot/images/synthesis.png) The team analyzed the survey and interview responses to identify the initial set of features for Co-Pilot and identify additional research that would need to be conducted by the team.

![wireframe](https://raw.github.com/wiki/openinternet/co-pilot/images/wireframe.png) The team conducted think aloud testing with five trainers where they asked the trainers to speak their thoughts as they moved through the mock wireframes of the user interface. This process allowed the team to understand how trainers wanted to interact with Co-Pilot and where the user-interface needed to be modified to support their needs.

![develop](https://raw.github.com/wiki/openinternet/co-pilot/images/develop.png) With feedback from the wireframes the Co-Pilot team began technical development of Co-Pilot. Technical development was done publicly on [Github](https://github.com/OpenInternet/co-pilot) where the rapid and flexible development process was connected to the research process through a [public issue queue](https://github.com/OpenInternet/co-pilot/issues).

![feedback](https://raw.github.com/wiki/openinternet/co-pilot/images/feedback.png) Throughout the development process the Co-Pilot team conducted formal and informal demonstrations to trainers and in-depth conversations with developers. These activities helped the team continuously evaluate their [prioritization of findings](https://github.com/OpenInternet/co-pilot/milestones?state=closed) from the original research phase.

![document](https://raw.github.com/wiki/openinternet/co-pilot/images//document.png) Once the Co-Pilot device was completed the Co-Pilot team focused on [documenting](https://github.com/OpenInternet/co-pilot/wiki) Co-Pilot's [setup](https://github.com/OpenInternet/co-pilot/wiki/Setup-Guide), [use](https://github.com/OpenInternet/co-pilot/wiki/Sample-Training-Activity), and [modification](https://github.com/OpenInternet/co-pilot/wiki/Plugin-Guide),  The team also took time to document their research findings to support future development in this area of work (this document).

# 5. Major Findings

## 5.1. Adoption: Making Co-Pilot valuable to the trainer community

## 5.2. Adaptation: Ensuring the growth and long-term stability of Co-Pilot

# 6. Limitations

# 6.1. Duty of Care: Simulating hostile environments without causing trauma

## 7. Recommendations

## 7.1. Simulations: The creation and sharing of accurate reproductions of regional censorship

## 7.2. Context Appropriate: Supporting the diversity of training environments

## 7.3. Documentation: Removing trainer uncertainty

# 8. Conclusion


# References

[1] [The full text of the needs assessment survey can be downloaded here.](https://raw.github.com/wiki/openinternet/co-pilot/docs/co-pilot_needs_assessment_survey.pdf)
[2] [The pdf version of this research and development document can be downloaded here.](https://raw.github.com/wiki/openinternet/co-pilot/docs/co-pilot_needs_assessment_survey.pdf)
