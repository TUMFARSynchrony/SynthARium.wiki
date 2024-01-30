# Installation Instructions
					
The instructions for setting up the experimental-hub are divided into 4 parts and build on top of each other: 

0) [Setting up Tools](#setting-up-tools)
    - [Checking Installed Versions](#checking-installed-versions)
    - [Creating a Virtual Environment](#creating-a-virtual-environment)
    - [Installing node and npm](#installing-node-and-npm)
1) [Installation and running](#installation-and-running) 
    - [Building and Running the Frontend](#building-and-running-the-frontend)
    - [Building and Running the Backend](#building-and-running-the-backend)
    - [(Optional) Building OpenFace for AU Filter](#optional-building-openface-for-au-filter)
2) [Hosting](#hosting) 
3) [Running an Experiment](#running-an-experiemnt)	

We did our best to make instructions as beginner friendly as possible and even conducted a take home onboarding study to improve these instruction which you can find the results of [here](https://dl.acm.org/doi/abs/10.1145/3594739.3610686). However, if you have any further suggestions for improvements or run into trouble with installation, head over to our [discussion forum](https://github.com/TUMFARSynchrony/experimental-hub/discussions/categories/installation-help).

## Setting up Tools
If you do not have any of the below requirements already installed, please first install them, otherwise skip ahead to [Installation and running](#installation-and-running).	

- python (at least version 3.10.3)[1] + pip
- node[2] and npm[3]
- git

[1]: current tested versions are 3.10.4, 3.10.6, 3.10.7, 3.11.6 Earlier python versions, e.g. 3.10.1 + 3.10.2, do not work. python version 3.12.00 will not work until some packages (i.e. av) have been updated to be used with it.

[2]: currently tested versions node are: v16.17.1, v19.4.0, v19.6.0, v19.7.0  

[3]: currently tested versions of npm are: 8.15.0, 9.4.0, 9.5.0, 9.6.1 

### Checking Installed Versions		

To check the version number of each of the above requirments, for python type `which python`, `which pip`, `npm`, or `node` in your terminal respectively. 
If you need to have multiple versions of a requirement, e.g. python, can use conda, for example, to manage them with conda e.g. `conda create -n synchrony_hub python=3.10.3`

### Creating a Virtual Environment

For maintaining isolated environments across different python projects, it is recommended to use virtual environments. If you don’t have it installed yet, use the following command:
 							
`$ pip install virtualenv`

or through [homebrew](https://formulae.brew.sh/formula/virtualenv) (if using OSX) or the Microsoft Store app (if using Windows)<!-- Add windows link -->. We recommend to create your venv in the root folder of the project code, e.g. within the cloned repo and you can setup your virtual environment for python dependencies using: 

OSX/Linix: `python3 -m venv exp-hub-venv`

Windows: `py -m venv exp-hub-venv`

Where you can name the venv (`exp-hub-venv` above) anything that suits your purpose best. You can activate the venv by running the following command in the same directory of your venv `source <name-of-venv>/bin/activate`	
 							
(Note : the command maybe python or either python3 depending on your installation and the PATH variable) <!-- TODO, link to figure out python version-->
				
### Installing node and npm
					
You can download and install the latest version of node and npm from its [official site](https://nodejs.org/en/download) for Windows, macOS and Linux. To verify the installation, run:
					
`$ node –version` `$ npm –version` 

### Installing git
			 							
Git can be installed following the guide from its [official downloads page](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). To confirm it is correctly installed, run:
 							
`$ git –version`	
		
If you are using git for the first time on your device, ensure that you have set up your login credentials. To set it up for the first time, use:
 							
`$ git config --global user.name "<Your github username>"`

`$ git config --global user.email "<email address linked to your github account>"`
					
---- 

## Installation and running
					
You can use the README files to setup the [backend](https://github.com/TUMFARSynchrony/experimental-hub/blob/main/backend/README.md) and [frontend](https://github.com/TUMFARSynchrony/experimental-hub/blob/main/frontend/README.md) respectively. If you need more instruction, use the guide below to setup the hub.
					
<!-- TODO: Add instructions for Beginners? -->
 <!-- Cloning the Code Repository -->
				 							
Using the terminal, navigate to your desired directory on and clone the GitHub repo `git clone https://github.com/TUMFARSynchrony/experimental-hub.git`
	 									 	
### Building and Running the Frontend

In your terminal, navigate into the frontend directory : `$ cd experimental-hub/frontend`
	
Install dependencies using: 

`$ npm install`

And then build the frontend: 

`$ npm run build`

Finally, to startg the frontend server go back to frontend directory in terminal:
					
`$ cd experimental-hub/frontend`

and start the frontend server using:

`$ npm start`
					
The synchrony-hub will now be accessible via the browser on http://localhost:3000
										
You should be able to see the following screen:
 
![Frontend Home Screen](./images/FrontendHomeNoSessions.png) 

note how no sessions are "loaded" or visible. This is because the backend is not yet running which we will start in the next section. 

### Building and Running the Backend

To start the backend server, open up a new terminal for the backend and navigate into the directory : 

`$ cd experimental-hub/backend`
 								
Make sure your [venv is activated]() and install the backend dependencies using:	
					
`$ pip install -r requirements.txt`

Now start the server using :
					
`$ python main.py`
					
(Note : You may need to use py/python/python3 depending on your installation and the PATH variable)

You should now be able to see the following screen with the experimental sessions loaded:
 
![Frontend Home Screen](./images/FrontendHome.png) 

<!-- ### Run the Backend Server -->			
<!-- #### Run the Frontend Server -->

### (Optional) Building OpenFace for AU Filter

If you intend to use the OpenFace AU filter for your experiments, then you must install the OpenFace project. There are two varieties of AU filter: real-time and async. The real-time filter displays the Action Unit values in the video stream and uses ZeroMQ as the communication channel between the hub and OpenFace. The async filter processes all frames into Action Unit values asynchronously so it doesn't show in the video stream and it uses RabbitMQ.

#### Real-Time
1. Install [cppzmq](https://github.com/zeromq/cppzmq).
2. Install OpenFace by cloning the project from the forked github [here](https://github.com/TUMFARSynchrony/experimental-hub-openface/tree/aykut-optimization) and this exact branch. Then follow the steps from the official documentation of [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki).

#### Async
1. Install [rabbitmq](https://rabbitmq.com/download.html).
2. Install [rabbitmq-c](https://github.com/alanxz/rabbitmq-c)
3. Install OpenFace by cloning the project from the forked github [here](https://github.com/TUMFARSynchrony/experimental-hub-openface/tree/aykut-norma-optimization) and this exact branch (different from the real-time). Then follow the steps from the official documentation of [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki).
---
					
### Hosting

Cloudflare is used to connect services to the Internet securely and make them highly available. We will be using Cloudflare to host our hub on the local network for testing purposes only.
					
1. Install Cloudflare from its official downloads page depending on your OS - Linux, macOS or Windows. 
2. Expose the backend server by creating a tunnel. But before running the below command, check that the
					
backend server is up.
 $ cloudflared tunnel --url http://localhost:8080
					
You should see a random url generated through which the backend server is now accessible on the Internet.
					
3. Copy the url generated above (backend server url) into the variable REACT_APP_BACKEND in the frontend/.env file. Verify that the frontend server is running on port 3000.
					
4. Expose the frontend server via another tunnel: $ cloudflared tunnel --url http://localhost:3000
					
You will see another randomly generated url, the synchrony hub is now accessible on your local network at this url. Test it by hitting the url from another device on the same network (using the same WiFi).
					
If everything worked, you will be able to see the tool home page like in Activity1.

--- 

## Running an Experiment
					
Now we would give you the chance to play the role of a Synchrony researcher and conduct your own experiment. In each experiment, there is an experimenter and multiple participants. For the purpose of this study, you will be joining as both the experimenter and as the participants. Please use different browser tabs to join as different participants.
					
1. Wehavecreatedanexperimenttemplate-calledthe“CONNECTIONTESTSESSION”thatyoucanuse for this activity. It has 10 participants and is visible on the homepage of our tool.
					
2. First, join the experiment as an experimenter:			
					
You should see a screen that looks like below. We will refer to this screen as the ‘Watching Room’.
			 							
Open a new browser tab and join the experiment as a participant, using the link:
 -> http://localhost:3000/experimentRoom/?participantId=a&sessionId=bbbef1d7d0
 							
Here you see a small video stream of yourself, we call this page the ‘Experiment Room’. If you go to the tab where the Watching Room is open, you should now see one new participant added.
 							
Similarly, join as multiple different participants using the below links:
 -> http://localhost:3000/experimentRoom/?participantId=b&sessionId=bbbef1d7d0 -> http://localhost:3000/experimentRoom/?participantId=c&sessionId=bbbef1d7d0 -> http://localhost:3000/experimentRoom/?participantId=d&sessionId=bbbef1d7d0 Did it work?
 If so, continue joining in separate tabs:
 -> http://localhost:3000/experimentRoom/?participantId=e&sessionId=bbbef1d7d0 -> http://localhost:3000/experimentRoom/?participantId=f&sessionId=bbbef1d7d0 -> http://localhost:3000/experimentRoom/?participantId=g&sessionId=bbbef1d7d0
 											
-> http://localhost:3000/experimentRoom/?participantId=h&sessionId=bbbef1d7d0 -> http://localhost:3000/experimentRoom/?participantId=i&sessionId=bbbef1d7d0 -> http://localhost:3000/experimentRoom/?participantId=j&sessionId=bbbef1d7d0
					
If you navigate to the ‘Watching Room’, you will see many participants are added as and when you join as a new participant (with every new browser tab). Please note down anything that you might observe during the above activity.
