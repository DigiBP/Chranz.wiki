# DigiBP Team Chranz - Innovative Idea submission

[![License](http://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
[![Deploy to Heroku](https://img.shields.io/badge/deploy%20to-Heroku-6762a6.svg?longCache=true)](https://heroku.com/deploy)

This page is used to document the results of a group projects at the module “Digitalization of Business Processes” which is a part of the master’s program in Business Information Systems at the University of Applied Science Northern Switzerland (FHNW). The goal of this project is to identify a process within a selected organization that requires improvements and develop a solution for its digitalization.

Authors: <br>
* Anja Lambinus
* Mengyang Li 
* Valeriia Afonina 



# Introduction 

Chranz AG is an SME and works in the banking industry. Chranz AG provides various services for regional banks in areas such as legal, IT management, controlling, risk management and marketing.  

With the created platform Chranz AG takes over the orchestration of different suppliers and ensures that the bank itself can concentrate in doing banking. The banks themselves can benefit from the larger community by sharing costs and regular exchanges among like-minded people.  

It is also important to develop the platform further in order to remain competitive. For this reason, an Innovation Board was founded at Chranz AG. This is led by an Innovation Manager of Chranz AG. However, all employees of Chranz AG and also the customer banks can bring new inputs.  


# AS-IS Process  

Nevertheless, the process is still unstructured and not very innovative itself. The ideas and inputs come unstructured by mail from employees or suppliers. The innovation manager and reviews the request. There are no clearly defined rules and the decisions are often subjective as to whether or not to pursue a topic. In case of a rejection, the request is informed. However, if the request is reviewed more deeply, an assignment is made to a business analyst. This analyst then performs a more in-depth analysis to determine whether the idea is fundamentally feasible. The decision is then communicated back to the Innovation Manager. An e-mail is also sent to the client if the idea is not pursued further. If the innovation can be implemented in the existing platform, the Innovation Manager takes it to the Innovation Board. Here a board decides whether the platform is also willing to pay for this idea or not. After the decision, the submitter is informed about the final status. If the answer is positive, the project is put on the roadmap to plan the implementation. Current version of non-digitalizedAS-IS process is shown on image below. A more detailed view of the process can be found also at the following link [AS-IS Process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/AS_IS_process.png)

![AS-IS Process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/AS_IS_process.png)

 __**short description of the img goes here?**__

## Issues: 

* Quality of request 

* Unstructured by E-Mail with bad information content 

* Must-information are often not covered 

* Innovation ideas are listed on a PowerPoint 

* High error rate due to manual work (forgotten, not current) 

* Unclear where the request is 

* The requester get only an information when the idea was cancelled 

* For the manager in Chranz AG sometimes it is not always clear which request are open and where they are 

* No clear rule for decision 

* Innovation Manager and Business Analyst decided more on the feeling than on clear rules 


To sum it up, due to the high level of manual activities, the process has a high potential for errors and is not very transparent. 

# TO-BE Digitalized Process 

To set a good example, the Innovation Manager looked at how to fix the problems. He concluded that the process should be automated as far as possible and monitored using a workflow tool. He decided to use Camunda to control the workflow. For the automation make formerly Integromat is used. Furthermore, the process will be checked so that the necessary quality can be ensured.  

The new digitalized process is shown on the following Figure.
![to-be process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to-be_process_with_webhooks.png)


**MORE DETAILED DESCRIPTION? Like step by step**
 
1.	The process starts with a google form filled out by a submitter.
![Google Form 1](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Google_form_01.png)
![Google Form 2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Google_form_02.png)
2.	The data then is stored in the customer database by submitting the application form **(add screenshot of the Google Sheet - should we enter some "real" data there because now we have always the same test row) **
3.	Afterwards it is sent to Camunda’s engine from Integromat as a post request containing all necessary data for the application process and the process starts automatically.  (add scenario screenshot showing some context) plus screenshot from Camunda also with visible namings **
![make_start_dialog_flow](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/make_start_event_dialog_flow.png)
![make_start_event_forms](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/make_start_event_forms.png)
![make_send_email](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/make_send_email.png)
![make_uclassify](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/make_uclassify.png)
4.	**next step and several screenshots**


Newly, the requests are only accepted by means of a form. Thanks to this form, the submitter knows immediately which information has to be provided. By storing the e-mail, automatically triggered e-mails inform the submitter as soon as the status of the request changes.  

To facilitate the work of the Innovation Manager, the request is checked immediately after receipt and automatically assigned to a topic using text mining. However, the Innovation Manager still has the possibility to intervene and eliminate any ambiguities in the request.  

To make the process more transparent, the system then checks the request according to defined criteria and decides whether the topic must be rejected or checked in more detail. Depending on the topic, the request is forwarded to another business analyst. The client is informed of the decision by e-mail. All checks and forwarding are automated.  

The assessment by the business analyst is carried out manually. However, there are fixed criteria that have to be checked and thus define the decision about a further assessment.  

Also after the decision about the feasibility will be informed automatically again. If the feedback is positive, the Innovation Manager takes over again and prepares the request for the Innovation Board. The final decision is deliberately made manually, since everyone on the board should stand behind it and no investment should be made on the basis of a DMN table.  

At the end, the Innovation Board is again informed by mail and, if the decision is positive, the innovation is placed on the roadmap.  

**Positive**

* The request is standardized and necessary information are communicated 

* For each request it can be checked in Camunda where it is 

* The requester is informed regularly per Mail about the status 

* The decisions for a cancellation or go further are clear defined 

**Negative**

* Process time could not be reduced as the Innovation Board is needed for final positive decision 

* xxx

# Decision Table
Add screenshots and explanations of rules
![DMN_specialist](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/DMN_specialist.png)
**DESCRIPTION HERE**
![DMN_topic_relevance](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/DMN_topic_relevance.png)
**DESCRIPTION HERE**
![DMN_topic_forwarding](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/DMN_topic_forwarding.png)
**DESCRIPTION HERE**

# Live Presentation
GIFs go here
From every step

# Conclusion


{| class="wikitable"
|-
! '''Question''' !! '''Conclusion'''
|-
| [[Datei:Q1 Workshop results.png|mini|alternativtext=Q1 Workshop results|Q1 Workshop results]] || While most students have a negative sentiment about waste in public places, which was expected, there are also a few positive remarks, as "responsiblity", "recycle" and "sort", making visible that students are already aware of the problem and know how everyone could tackle the overall issue of waste.
|-
|[[Datei:Q2 Workshop results.png|mini|alternativtext=Q2 Workshop results|Q2 Workshop results]] || The students had a bad prediction of their personal future environment. Trash will cause global warming and affect the future environment in a negative way. 
|-
|[[Datei:Q3 Workshop results.png|mini|alternativtext=Q3 Workshop results|Q3 Workshop results]] || Other people are not only considered to treat waste and disposal irresponsibly, but also to be ignorant and selfish about this topic. Altough this might not be the case for each individual, people are nevertheless willing to tell others the consequences to make them aware of the situation.
|-
|[[Datei:Q4 Workshop Results.png|mini|alternativtext=Q4 Workshop results|Q4 Workshop results]] || Workshop participants did not only consider removal of trash in nature as a governmental duty, but mainly a duty for everyone. 
|-
|[[Datei:Q5 Workshop results.png|mini|alternativtext=Q5 Workshop results|Q5 Workshop results]] || Out of 17 survey participants, only 5 were not willing to either provide funding or to take an active part themselves. 6 participants were willing to act, 3 willing to provide funding and 3 even willing to provide both. As a result, the perception of the personas in the ecosystem has improved and led to the conclusion, that the base of volunteers for CleanUpArmy is bigger than expected. 
|-
|[[Datei:Q6 Workshop results.png|mini|alternativtext=Q6 Workshop results|Q6 Workshop results]] || Instead of a main focus on the will to survive as a driver, most participants believed that rather social needs and eros are influencers to fight trash in nature. 
|-
|[[Datei:Q7 Workshop results.png|mini|alternativtext=Q7 Workshop results|Q7 Workshop results]] || Altough in Question 7, the majority voted for social needs and eros as the main drivers to clean the nature, the prediction if humanity will survive, looks disheartening as only 5 out of 13 think that humanity will survive. The answers therefore seem to be contradictive as answers to Q8 rather point out that survival should be the main driver to fight trash.
|}