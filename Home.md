# DigiBP Team Chranz - Innovative Idea Submission

[![License](http://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
[![Deploy to Heroku](https://img.shields.io/badge/deploy%20to-Heroku-6762a6.svg?longCache=true)](https://heroku.com/deploy)


![Logo Banner](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Chranz_logo_2.png)

This page is used to document the results of a group project for the module “Digitalization of Business Processes” which is a part of the master’s program in Business Information Systems at the University of Applied Science Northern Switzerland (FHNW). The goal of this project is to identify a process within a selected organization that requires improvements and develop a solution for its digitalization.

Authors: <br>
* Anja Lambinus
* Mengyang Li 
* Valeriia Afonina 



# Introduction 

Chranz AG is a SME and works in the banking industry. Chranz AG provides various services for regional banks in areas such as legal, IT management, controlling, risk management and marketing.  

With the created platform, Chranz AG takes over the orchestration of different suppliers and ensures that the bank itself can concentrate in doing banking. The banks themselves can benefit from the larger community by sharing costs and maintaining a regular exchange among peers.  

It is also important to develop the platform further in order to remain competitive. For this reason, an Innovation Board was founded at Chranz AG. This is led by an Innovation Manager of Chranz AG. However, all employees of Chranz AG and also the customer banks can bring new inputs. To give an overview of which cases are treated in innovation process some real innovation cases are listed [here](https://github.com/DigiBP/Chranz/blob/master/Artefact/various/Real%20case%20example.png). 


# AS-IS Process  

Although the process is about innovation, the process is unstructured and not very innovative itself. The ideas and inputs come unstructured by e-mail from employees or suppliers. The Innovation Manager receives the request and reviews it. There are no clearly defined rules and the decisions are often subjective as to whether or not to pursue a topic. In case of a rejection, the request is informed. However, if the request is reviewed in more detail, a Business Analyst is assigned. This analyst performs a more in-depth analysis to determine whether the idea is fundamentally feasible. The decision is then communicated back to the Innovation Manager. An e-mail is also sent to the client if the idea is not pursued further. If the innovation can be implemented in the existing platform, the Innovation Manager takes it to the Innovation Board. This board decides if the platform is willing to pay for this idea or not. After the decision, the submitter is informed about the final status. If the answer is positive, the project is put on the roadmap to plan the implementation. Current version of non-digitalized AS-IS process is shown on image below. A more detailed view of the process can be found also at the following link [AS-IS Process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/AS_IS_process.png). <br>

![AS-IS Process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/AS_IS_process.png)


## Issues

Currently, the innovation process presents some problems. In the following, these are listed and considered for the redesign of the process:

__**Quality of request**__ 

* Unstructured by e-mail with bad information content 

* The list of required information is not published yet and therefore not covered in the request

__**Innovation ideas are listed on a PowerPoint**__

* High error rate due to manual work (forgotten, not current) 

__**Unclear which status the request has**__

* The requester get only an information when the idea was cancelled 

* For the manager in Chranz AG sometimes it is not always clear which request are open and where they are 

__**No clear rule for decision**__ 

* Innovation Manager and Business Analyst decided more on the feeling than on clear rules 

__**To sum it up, due to the high level of not automated activities, the process has a high potential for errors and is not very transparent.**__ 

# TO-BE Digitalized Process 

To set a good example, the innovation manager considered how the problems could be solved. She concluded that the process should be automated as much as possible and monitored using a workflow tool. Therefore, she decided to get support from a group of students who attend the subject "Digitalization of Business Process". 
They sat down and analyzed the problems in the current process and proposed a To-Be process that includes several automations. The entire process is now workflow driven with the help of Camunda. For the automation Make (formerly Integromat) is used, where other tools like Uclassify can be connected. A more detailed description of the process can also be found at the following link [TO-BE Process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/TO_BE_process.png)  .

The new digitalized process is shown on the following figure:
![to-be process Chranz](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/TO_BE_process.png)


## Comparative analysis

Below a comparison of all steps of the process between AS-IS and TO-BE is made to show explicit which task could be improved and which are still done by an employee.

| AS-IS process | Description   |TO-BE process  | Description   |      Link     |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| ![as-is start](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_start.PNG)  | The submitter send an e-mail to the Innovation Manager who has to confirm the receipt manually. The quality of the request is often insufficient, as no clear rules are set and no template exist. | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_start.PNG)| With the new process the submitter can go to the innovation website and submit the idea by a form or Chatbot. All necessary information are submitted. Additional to that the submitter gets an automated e-mail with the confirmation of receipt. | [Step 1 (structured request)](https://github.com/DigiBP/Chranz/wiki#step-1) <br><br>[Step 2 (Mail confirmation)](https://github.com/DigiBP/Chranz/wiki#step-2) | 
| - | - |![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_uclassify.PNG) | With the new process, the topic of the request is set with a classifier, which is used for the first decision. Nevertheless the Innovation Manager gets the request afterwards and has the possibility to specify the request or change the topic.| [Step 3](https://github.com/DigiBP/Chranz/wiki#step-3)| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_check_idea.PNG) | -  | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_check_idea.PNG)| According to fixed rules the topic will be classified as relevant or not.  | [Decision 1](https://github.com/DigiBP/Chranz/wiki#decision-table-1) |
| ![as-is check idea](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_check_idea.PNG) | At this point the idea is checked by the Innovation Manager. If the request is not complete or unclear, she will contact the submitter to specify. Afterwards the Innovation Manager decide if the request ist intereesting and a deeper analysis is needed or the topic is not relevant. | ![to-be check idea](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_check_idea.PNG) ![to-be relevance](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_relevance.PNG)| In the new process the idea is still checked by the Innovation Manager self. She has the possibility to make changes as well for the topic so that the Decision table will work properly. According the decision table the topic will be forwarded to Buisness Analyst or cancelled.| [Decision 1](https://github.com/DigiBP/Chranz/wiki#decision-table-1) |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_cancel_1.PNG)  | If the topic is not relevant an information e-mail with reject reason was sent to the requester by the Innovation Manager.  | ![to be cancel 1](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_cancel_1.PNG)  | This step is now automatized and the e-mail is sent from the system.  | [Step 4](https://github.com/DigiBP/Chranz/wiki#step-4)  |
| - | -  | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_inform_1.PNG)| In difference to the As-Is process the submitter gets informed by an automated e-mail that the topic gets a deeper analysis from the Business Analyst.  | [Step 5](https://github.com/DigiBP/Chranz/wiki#step-5)  |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_forward.PNG)  | Before updating the process, the Business Analyst was informed by the Innovation Manager orallor by e-mail.  | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_forward.PNG)  | With the new process the order is directly placed in Camunda to the correct Business Analyst according to the decision table.   | [Decision 2](https://github.com/DigiBP/Chranz/wiki#decision-table-2)  |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_feasibility.PNG)  | In the As-Is process, the Business Analyst evaluates the topic and decided directly if the topic goes to the Innovation Board or is rejected.  |  ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_feasibility.PNG)![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_feasibility%20check.PNG)  | The evaluation is done by the Business Analyst. For the closing of the task he/she can select different comments. According to them the decision table accept or reject the request. | [Decision 3](https://github.com/DigiBP/Chranz/wiki#decision-table-3)  |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_cancel_2.1.PNG)  ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_cancel_2.2.PNG)| If the topic is rejected, the Business Analyst informs the Innovation Manager, who has to send an e-mail on her self.| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_cancel_2.PNG) | After changing the process, the e-mail is sent automatically when the idea isn't feasible and the Innovation Manager does not need to be involved.  |  [Step 6](https://github.com/DigiBP/Chranz/wiki#step-6)  |
| - | -  | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_inform_2.PNG)| Like usual, in the new process the submitter gets informed about the forwarding to the next stage, when the idea is accepted.  | [Step 7](https://github.com/DigiBP/Chranz/wiki#step-7)  |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_forward_im.PNG)  | To make sure that the idea will be discussed, the Innovation Manager needs to be informed about the analysis.  | -  | -  | - |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_innoboard.PNG)  | The Innovation Manager prepare the slides with the necessary information that the topic can be discussed in the Innovation Board for a final decision.   | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_innoboard.PNG)  |With the workflow process the Innovation Manager gets the task automatically in Camunda. The step self could not be optimised. The Innovation Manager has still to prepare the presentation and take the topic to the Innovation Board for the final decision.| User Task |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_cancel_3.PNG)  | As before, if the topic is declined, the Innovation Manager inform manually the submitter.  | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_cancel_3.PNG)  | The system sends the automated information like before.  | [Step 8](https://github.com/DigiBP/Chranz/wiki#step-8)  |
|![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_accepted.PNG)  | If the topic is accepted, it is the first time that the submitter gets informed about the status. This task is done by the innovation manager.  | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_confirm_3.PNG)  | The e-mail for the confirmation of the idea is sent by the system too.| [Step 9](https://github.com/DigiBP/Chranz/wiki#step-9)  |
| ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/as_is_roadmap.PNG)  | As soon the topic is accepted it has to be put on the project roadmap for the project planning. | ![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/to_be_roadmap.PNG)  | This step is still done by the Innovation Manager.  | User Task  |

## Digitalization steps 
Below the digitalized steps are described in detail:

### Step 1

The process starts on the [Webpage](https://sites.google.com/view/chranz-idea-submission) where two options are offered to a submitter: to fill out the [Google Form](https://sites.google.com/view/chranz-idea-submission/google-form) or to start a conversation with the [Chatbot](https://sites.google.com/view/chranz-idea-submission/chatbot).
![Website Chranz AG](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/website_home.png)<br><br>
On this page the process can be started with [Google Form](https://sites.google.com/view/chranz-idea-submission/google-form).
![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/website_google_form.png)<br><br>
On this page the process can be started with [Chatbot](https://sites.google.com/view/chranz-idea-submission/chatbot).
![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/website_dialogflow.png)

The data collected from the Google Form and the Chatbot then is stored in two separate databases in a form of Google Sheets:
![](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/google%20sheet.PNG)

Afterwards it is sent to Camunda’s engine from Integromat as a post request containing all necessary data for the application process and the process starts automatically according the rules in make:<br>
Link to export of [make Step 1 with Dialog Flow](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/01_Start%20with%20Chatbot.json).
![01_Start with Dialog Flow](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/01_Start%20with%20Dialog%20Flow.PNG)<br>

Link to export of [make Step 1 with Google Form](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/01_Start%20with%20Google%20Form.json).<br>
<img src="https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/01_Start%20with%20Google%20Form.PNG" height="200" />

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 2
After submitting the form a confirmation e-mail is send automatically:<br>
Link to export of [make Step 2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/02_Mail%20confirmation%20receipt.json).<br>
![02_Mail confirmation receipt_fixed version](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/02_Mail%20confirmation%20receipt_fixed%20version.PNG)

E-mail which the submitter receives:<br>
![Mail confirmation](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20confirmation%20receipt.png)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 3
The topic is set from Uclassify based on the text in innovation idea:<br>
Link to export of [make Step 3](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/03_Uclassify.json).<br>
![03_Uclassify](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/03_Uclassify.PNG)<br>

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 4
If the idea doesn't fit to the topic list, it will be cancelled and the submitter is informed by e-mail:<br>
Link to export of [make Step 4](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/04_Mail%20rejection%20Topic.json).<br>
![04_Mail rejection Topic](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/04_Mail%20rejection%20Topic.PNG)<br>

E-mail which the submitter receives:<br>
![Mail rejection Topic](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20rejectionTopic.PNG)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 5
If the topic will be forwarded to the Business Analyst, the submitter will be informed by e-mail:<br>
Link to export of [make Step 5](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/05_Mail%20forward%20to%20BA.json).<br>
![05_Mail forward to BA](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/05_Mail%20forward%20to%20BA.PNG)<br>

E-mail which the submitter receives:<br>
![Mail forward to BA](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20forward%20to%20BA.PNG)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 6
If the topic is not feasible, the submitter gets a e-mail with the reason of rejection:<br>
Link to export of [make Step 6](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/06_Mail%20rejection%20feasibility.json).<br>
![06_Mail rejection feasibility](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/06_Mail%20rejection%20feasibility.PNG)<br>

E-mail which the submitter receives:<br>
![Mail rejection feasibility](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20rejection%20feasibility.PNG)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 7
If it's an innovation idea, the submitter will be informed about forwarding to Innovation Board:<br>
Link to export of [make Step 7](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/07_Mail%20forward%20to%20IB.json).<br>
![07_Mail forward to IB](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/07_Mail%20forward%20to%20IB.PNG)<br>

E-mail which the submitter receives:<br>
![Mail forward to IB](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20forward%20to%20IB.PNG)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 8
If the topic is rejected by the Innovation Board, the submitter is informed by e-mail: <br>
Link to export of [make Step 8](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/08_Mail%20rejection%20IB.json).<br>
![08_Mail rejection IB](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/08_Mail%20rejection%20IB.PNG)<br>

E-mail which the submitter receives:<br>
![Mail rejection IB](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20rejection%20IB.png)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Step 9
If the idea is accepted by the Innovation Board, the submitter is informed that the project is put on Roadmap:<br>
Link to export of [make Step 9](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/09_Mail%20confirmation%20Roadmap.json).<br>
![09_Mail confirmation Roadmap](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/09_Mail%20confirmation%20Roadmap.PNG)<br>

E-mail which the submitter receives:<br>
![Mail confirmation Roadmap](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/Mail%20confirmation%20Roadmap.png)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

## Decision Tables
Below all decision tables which are implemented in the process are listed and explained.

### Decision Table 1
The first decision is made in the beginning of the process. This table will be updated once a year in the management board after a strategic discussion. For example it was decided that only topics which are established in Switzerland are checked more in detail. The platform does not want to devote an above-average amount of resources to a pilot project. Additional to that, some topics are more interesting than others. A reason could be that, in the past, several ideas were already declined or the topic does not map with the strategy.<br>
Link to export of [DMN Table 1](https://github.com/DigiBP/Chranz/blob/master/Artefact/Processes/TO_BE%20DMN%20Topic%20relevance.dmn).<br>
![DMN_topic_relevance](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/DMN_topic_relevance.png)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Decision Table 2
To automate the process the following decision table shows which Business Analyst takes responsible for which topic. The topic list will be updated after the management board as well. Due to technical increase new topics can be detected and be relevant.<br>
Link to export of [DMN Table 2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Processes/TO_BE%20DMN%20Specialist.dmn).<br>
![DMN_specialist](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/DMN_specialist.png)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

### Decision Table 3
The last table is relevant for the deeper analysis. according to this table the Business Analyst can give feedback about the feasibility. It can happen that the topic is feasible but is more an operative topic. In this case it will be rejected in the innovation process but the submitter will be informed and he can open a regular change request.<br>
Link to export of [DMN Table 3](https://github.com/DigiBP/Chranz/blob/master/Artefact/Processes/TO_BE_DMN%20Topic%20forwarding.dmn).<br>
![DMN_topic_forwarding](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/DMN_topic_forwarding.png)

[Go back to the table](https://github.com/DigiBP/Chranz/wiki#comparative-analysis)

## Improvements

Newly, the requests are only accepted by means of a Google form or via a conversation with the DialogFlow Chatbot. Thanks to this options, the submitter knows immediately which information has to be provided. By submitting the form or by finishing a conversation with the Chatbot, automatically triggered e-mails inform the submitter about all the status of the request changes.

To facilitate the work of the Innovation Manager, the request is checked immediately after receipt and automatically assigned to a topic using text mining. However, the Innovation Manager still has the possibility to intervene and eliminate any ambiguities in the request.

To make the process more transparent, the system then checks the request according to defined criteria and decides whether the topic must be rejected or checked in more detail. Depending on the topic, the request is forwarded to a Business Analyst. The client is informed of the decision by e-mail. All checks and forwarding are automated.

The assessment by the Business Analyst is carried out personally without automatization of the process. However, there are fixed criteria that have to be checked and thus define the decision about a further assessment.

Also after the decision about the feasibility, the submitter will be informed automatically again. If the feedback is positive, the Innovation Manager takes over again and prepares the request for the Innovation Board. The final decision is deliberately not automated, since everyone on the board should stand behind it and no investment should be made on the basis of a DMN table.

At the end, the Innovation Board is again informed by e-mail, and if the decision is positive, the innovation is placed on the roadmap.

# Conclusion
With the redesign, a large part could be automated and the satisfaction internally as well as with the submitters could be increased. Especially the automatic sending of e-mails with intermediate information and the new created website where the request can be placed and additional information could increase the satisfaction of the submitter. 

The newly clearly defined rules do not only help internally with the decision. Thanks to them, the rejections can be better justified and are more comprehensible for the submitters. The decision table with the relevant topics is discussed with all customers in January and adjusted if necessary and clearly communicated on the website. 

Thanks to the overview in Camunda, it is always clearly visible at which point the request stands and thanks to the order placement via Camunda, the e-mail flood could be reduced a bit. It is also ensured that no request is forgotten anymore.

Basically, the problem points could be eliminated and satisfaction increased. Only the overall processing time could not be improved. However, this is difficult to achieve because the Innovation Board only meets once a month and makes the final decision on an introduction. On the other hand, the processing time of the employees could be reduced. 

The proof of concept could successfully completed with the digitalization of the innovation process. This allows further optimization in other processes like Roadmap planning or Change Request. If this happen those process can be connected to each other.

**Positive**

* The request is standardized and necessary information are communicated 
* For each request it can be checked in Camunda where it is 
* The requester is informed regularly per e-mail about the status 
* The decisions for a cancellation or go further are clear defined 
* The working time per employee could be reduced due to automated tasks
* Website for the Innovation Process is created and includes the Chatbot and Google Form and additional information 


**Negative**

* Process time could not be reduced as the Innovation Board is needed for final positive decision
* The innovation process has no interface to the roadmap or Change Request at the moment. In this case the request cannot be forwarded automated, the innovation process has to be cancelled and the other process has to be started manually

# Error Handling
Initially the scenario for the [Step 2](https://github.com/DigiBP/Chranz/wiki#step-2) - automatically sending email to submitter, was created with a Webhook and the process was running perfectly. 

![02_Mail confirmation receipt](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/02_Mail%20confirmation%20receipt.PNG)

But we were aware of the weakness of our process, i.e., if any of the service tasks crashes, the process would get stuck, that's why we tried to test our process with hundreds of requests. At one point of time, the service task of sending email confirmation of receipt of innovation idea started to show problems. There is a lag in time till the external task appears on the worklist, and as the Webhook is constantly pulling tasks, the scenario would get a task without any variable values, resulting in the crash of the scenario. The scenario would need to be run several times manually until the necessary variables were received to automatically send the email. 

![error_handling_1](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/error_handling_1.png)
![error_handling_2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/error_handling_2.png)

Sleep (Tools) of 10s was tried without success.

![error_handling_3](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/error_handling_3.png)

To solve the possible problem of a scenario crash because of network waiting time, a filter was implemented for the connection of "HTTP make a request" and "Send an email" elements. The scenario will be executed after getting the needed variable "submitterEmail" (and therefore all other variables) and it will wait until it gets the variable, but it will not crush. So for the final version it was decided to keep this version. 
Automatization in [make Step 2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/02_Mail%20confirmation%20receipt.json):

![02_Mail confirmation receipt_fixed version](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/02_Mail%20confirmation%20receipt_fixed%20version.PNG)
![error_handling_4](https://github.com/DigiBP/Chranz/blob/master/Artefact/Images/error_handling_4.png)

The rest of the email sending service tasks endured the hundreds of tests and function perfectly, so we believe their risks of crashes are relatively low. However, if in the future, some of them experience similar problems, the solution is already in Step 2 and could be quite easily implemented.

# Video of the Workflow

Request by Chatbot, cancelled because of the maturity level:<br>
![Chatbot 1](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Chatbot-1.gif)<br>

Request by Chatbot, cancelled because of the feasibilty analysis:<br>
![Chatbot 2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Chatbot-2.gif)<br>

Request by Chatbot, cancelled because of Innovation Board decision:<br>
![Chatbot 3](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Chatbot%203.gif)<br>

Request by Chatbot, idea accepted:<br>
![Chatbot 4](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Chatbot%204.gif)<br>

Request by Google form, cancelled because of the maturity level:<br>
![Google form 1](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Google-form-1.gif)<br>

Request by Google form, cancelled because of the feasibilty analysis:<br>
![Google form 2](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Google-form-2.gif)<br>

Request by Google form, cancelled because of Innovation Board decision:<br>
![google form 3](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Google-form-3.gif)<br>

Request by Google form, idea accepted:<br>
![google form 4](https://github.com/DigiBP/Chranz/blob/master/Artefact/Video/Google-form-4.gif)<br>

# Artefact

* [BPM-Processes inclusive DMN](https://github.com/DigiBP/Chranz/tree/master/Artefact/Processes)
* [Workflow in Camunda](https://digibp.herokuapp.com/camunda/app/tasklist/default/#/?searchQuery=%5B%5D&filter=4802bb7f-f9ef-11ea-a35f-9a370aa1b3d1&sorting=%5B%7B%22sortBy%22:%22created%22,%22sortOrder%22:%22desc%22%7D%5D)
* [Scenario in Make](https://eu1.make.com/29939/scenarios?folder=23367&tab=all)
* [Export of Make](https://github.com/DigiBP/Chranz/tree/master/Artefact/Digitalisation)
* [Dialogflow - Chatbot](https://dialogflow.cloud.google.com/#/agent/chranzinnovationideaappli-mudw/intents)
* [Export of Dialogflow](https://github.com/DigiBP/Chranz/blob/master/Artefact/Digitalisation/Chatbot.zip)
* [Website for Innovation Request](https://sites.google.com/view/chranz-idea-submission/home)
* [Google Form](https://docs.google.com/forms/d/1DukQfGMOBTPh1xMke2oEadI8fDVndSchzFRHwLMm8UQ/edit)
* [Uclassify (own trained)](https://www.uclassify.com/manage/classifiers/team-chranz)
* [Google Sheet for Google Form](https://docs.google.com/spreadsheets/d/12_H4ggEeasLXEfT72080FYjWcgoR6u0-_e9bJkWn5hs/edit?resourcekey#gid=486389669)  -> Please log in with Gmail account or ask for access
* [Google Sheet for Chatbot](https://docs.google.com/spreadsheets/d/15mPaGehm32Bxs6qGlBPsQkI-NH1no8703--bKqPQDg8/edit#gid=0)  -> Please log in with Gmail account or ask for access
* [Real request example](https://github.com/DigiBP/Chranz/blob/master/Artefact/various/Real%20case%20example.png)
* [Video of the workflow](https://github.com/DigiBP/Chranz/tree/master/Artefact/Video)
* [Powerpoint](https://github.com/DigiBP/Chranz/tree/master/Artefact/Pitch)
* [Wiki in GitHub](https://github.com/DigiBP/Chranz/wiki)

