## What does NEURO-LEARN do?

NEURO-LEARN is a decentralized solution for pattern analysis of neuroimaging data. It helps neuroscientists to solve the issues of high dimension and low sample size of neuroimaging data by collaborative data and workflow sharing. _(Note: the username and password for the demo page are both 'admin'.)_

## Prerequisites

- Although NEURO-LEARN provides an easy-to-use platform for the pattern analysis of derived neuroimaging data, we expect you to have the basic knowledge of what machine learning techniques does and how to use them;
- The web application of NEURO-LEARN is developed and tested on a Ubuntu machine, hence we suggest you to access it via a Ubuntu machine as well. However, you are welcome to use it on a Windows machine and inform us of any problem you encounter during the usage;
- Before using NEURO-LEARN as a solution for pattern analysis of neuroimaging data, we strongly recommend you to read our paper so that you can have a general idea of what we are trying to accomplish by NEURO-LEARN.

## Join A Project

As data are organized by projects, users can join different projects in order to upload and manage their data.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/projects_overview.png?raw=true" alt="projects_overview" width="800px"></div>
By clicking on the profile button, users can check their profile and joined projects.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/avatar_button.png?raw=true" alt="avatar_button" width="800px"></div>

## Prepare Data

As our data preparation workflows are still under development, you can refer to [DPABI/DPARSF Course](http://www.rfmri.org/Course) for the preprocessing workflows of structural/functional MRI.  
Note that the format of the datasets are defined in the dataset templates, which can be downloaded from the project overview page.

## Upload Data

Uploading a dataset is as easy as clicking a button.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/projects_data.png?raw=true" alt="projects_data" width="800px"></div>

## Configure A task

For a particular machine learning task, the way to create it is submitting a task form containing the configuration of it, including task name, task type, project name, train data, label, feature selection, estimator, CV type, test data(optional), and note.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/new_machine_learning_task.png?raw=true" alt="new_machine_learning_task" width="800px"></div>

## View A Report

To view a report, you can click the message button on the top bar and go to the submissions overview page.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/message_dropmenu.png?raw=true" alt="message_button" width="800px"></div>
In this page, you can see the static of submitted tasks can double-click on a recent task to view its report.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/analysis_overview.png?raw=true" alt="analysis_overview" width="800px"></div>
You can also click on 'SHOW ALL' to see all the submissions, where you can select multiple tasks and view their reports at the same time.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/multi-select_submissions.png?raw=true" alt="multi-select_submissions" width="800px"></div>
The viewer page is where you can see the reports, and the reports provide sufficient information for you to evaluate your tasks.
<div align="center"><img src="https://github.com/Raniac/NEURO-LEARN/blob/master/doc/img/multi-reports_viewer.png?raw=true" alt="multi-reports_viewer" width="800px"></div>

## Next Step

Now that you are familiar with how to use the web app provided by NEURO-LEARN, the next step would be reading the [reference](https://github.com/Raniac/NEURO-LEARN/wiki/Reference) and grasp the full functionality of it.