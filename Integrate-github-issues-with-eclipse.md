# Integrate github issues with eclipse
to Integrate github issues with eclipse please follow these instructions
if this process did not secceed and you need further help please open an issue with pics 

## install egit

* in the eclipse navegation bar click help->install new software
* under work with field enter  http://download.eclipse.org/egit/updates
* select all and follow the installation process by clicking next and agreeing to the terms and click finish
* wait until the insallation finishs (there will be a progress in the bottom right corner)
* a pop-up message will ask you to restart eclips - choose restart now

## install the GitHub Mylyn connector

* in the eclipse navegation bar click help->install new software
* choose "add" (to the right of work with field)
* under name enter  GitHub Mylyn Connector and under location enter http://download.eclipse.org/egit/github/updates
* select all and follow the installation process by clicking next and agreeing to the terms and click finish
* wait until the insallation finishs (there will be a progress in the bottom right corner)
* a pop-up message will ask you to restart eclips - choose restart now

## adding our repo's tasks

* right click on the project in the project explorer ans select properties
* in the left side bar click on task repository
* select add task repository and choose GitHub issues from the pop up list
* in the server field enter our repo url https://github.com/TechnionYP5779/team6 and fill your GitHub credentials
* in the eclipse navegation bar click window->show view->task list
* in the new view that opens choose new query
* select team6 issues, give it a title and click finish
* at this point you are suppose to see our issues in the task list window




