# Installer Installation Instructions



# Manual Installation Instructions
					
If you decided to manually set up the project, you likely have already forked our project and would like to make your own modifications to the code! 🧑‍🔬 That's very exciting and let us know how it goes in our [Github Discussions Page](https://github.com/orgs/TUMFARSynchrony/discussions/categories/installation-help). The instructions for setting up the SynthARium Project are divided into 2 parts: 

0) [Setting up Tools](#setting-up-tools)
    - [Checking Installed Versions](#checking-installed-versions)
    - [Creating a Virtual Environment](#creating-a-virtual-environment)
    - [Installing node and npm](#installing-node-and-npm)
1) [Installation and running](#installation-and-running) 
    - [Building and Running the Frontend](#building-and-running-the-frontend)
    - [Building and Running the Backend](#building-and-running-the-backend)
    - [Building OpenFace for AU Filter](#building-openface-for-au-filter)	

We did our best to make instructions as beginner friendly as possible and even conducted a take home onboarding study to improve these instruction which you can find the results of [here](https://dl.acm.org/doi/abs/10.1145/3594739.3610686). However, if you have any further suggestions for improvements or run into trouble with installation, head over to our [discussion forum](https://github.com/TUMFARSynchrony/experimental-hub/discussions/categories/installation-help).

## Setting up Tools
If you do not have any of the below requirements already installed, please first install them, otherwise skip ahead to [Installation and running](#installation-and-running). If you think you already have Python installed, please check to make sure it meets the version requirements. If your system has Python installed with a version between 3.10.3 and 3.12, you do not need to reinstall Python. 

- python (at least version 3.10.3)[1] + pip
- node[2] and npm[3]
- git

[1]: current tested versions are 3.10.4, 3.10.6, 3.10.7, 3.10.9, 3.11.6 Earlier python versions, e.g. 3.10.1 + 3.10.2, do not work. python version 3.12.00 will not work until some packages (i.e. av) have been updated to be used with it.

[2]: currently tested versions node are: v16.17.1, v19.4.0, v19.6.0, v19.7.0  

[3]: currently tested versions of npm are: 8.15.0, 9.4.0, 9.5.0, 9.6.1 

### Checking Installed Versions		

To check the version number of each of the above requirements, for python type `which python`, `which pip`, `npm`, or `node` in your terminal respectively. 
If you need to have multiple versions of a requirement, e.g. python, can use conda, for example, to manage them with conda e.g. `conda create -n synchrony_hub python=3.10.3`

If you need detailed instructions for how to install python, follow these steps to install Python 3.11.4 to your computer:


(Optional) Youtube links show how to install python on your machine for [Windows](https://www.youtube.com/watch?v=m9I-YpOjXVQ) and [Mac](https://www.youtube.com/watch?v=nhv82tvFfkM)

#### Step 1: Download Python 3.11.4
- Open your web browser and navigate to the official Python website: [https://www.python.org/downloads/release/python-3114/](https://www.python.org/downloads/release/python-3114/)
- Choose the Correct Installer: \
On the Python 3.11.4 release page, scroll down to the "Files" section. Select the appropriate installer for your operating system:\
Windows: Download the "Windows installer (64-bit)" or "Windows installer (32-bit)" depending on your system architecture.\
macOS: Download the "macOS 64-bit universal2 installer."\
Linux: Linux users generally prefer to install Python via their package manager, but you can also download the source code and compile it.\



#### Step 2: Install Python 3.11.4
Follow the installer prompts (see below for step-by-step guide).
Windows: Locate the downloaded installer file and double-click to run it. In the image below you will see the Python installation screen.
<img width="614" alt="image" src="https://github.com/user-attachments/assets/f26e1a5a-d325-4ff7-bb00-a6bdbacb27a4">

On the first screen, check the box that says "Add python.exe to PATH." This step is crucial as it allows you to run Python from the command line.
Click on "Customize installation" to customize and allow all users on the computer to reach python. 
<img width="681" alt="image" src="https://github.com/user-attachments/assets/8f2c41ee-2b54-49b5-a200-86c9db00fa51">

<img width="718" alt="image" src="https://github.com/user-attachments/assets/1b7fca07-cb36-42c4-b689-f18763057941">


The installer will proceed with the installation. Once completed, you can click "Close."

macOS: Locate the downloaded .pkg file and double-click to run it.
Follow the Installation Wizard:
<img width="624" alt="image" src="https://github.com/user-attachments/assets/a264a128-4a73-46e7-9cad-d6b53042f73a">

Follow the on-screen instructions to install Python. The installer will guide you through the steps.

Linux: Most Linux distributions allow you to install Python via the package manager. For example, on Ubuntu, you can run:
> sudo apt update
> sudo apt install python3.11
Note that you might need to add a repository or update your package list depending on your distribution.

Step 3: Verify Python Installation
Regardless of your operating system, ensure that Python is properly installed and accessible from the command line. Open a terminal or command prompt and type the following command:
> python --version
or
> python3 --version
The output should display the installed version as Python 3.11.4.

By following these steps, Python 3.11.4 should be successfully installed on your system, allowing you to proceed with the installation of the SynthARium project.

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
					
In this section, we want to explain how to setup and run the experimental hub.

<!-- TODO: Add instructions for Beginners? -->
				 							
First, using the terminal, navigate to your desired directory on and clone the GitHub repo `[git clone https://github.com/TUMFARSynchrony/experimental-hub.git](https://github.com/TUMFARSynchrony/SynthARium.git)`
	 									 	
### Building and Running the Frontend

In your terminal, navigate into the frontend directory:

`$ cd SynthARium/frontend`

First, we need to install dependencies using:

`$ npm install`

Now we have two choices, either running the frontend in developer mode or building it, so it can be served through the backend.

#### Running in developer mode
You can run the frontend directly which is recommended for (frontend) developing, because changes in the code are automatically propagated when reloading. You can do it by:

`$ npm start`

The server will now be accessible on `http://localhost:3000`.

You should be able to see the following screen:
![Frontend Home Screen](./images/FrontendHomeNoSessions.png) 
> [!NOTE]
> Note how no sessions are "loaded" or visible. This is because the [backend](#building-and-running-the-backend) is not yet. 


#### Building the frontend
You can also build the app for production in the `build` folder.

`$ npm run build`

Now the frontend can be served using the backend. See below.
										
### Building and Running the Backend

To start the backend server, open up a new terminal for the backend and navigate into the directory:

`$ cd SynthARium/backend`
 								
Make sure your [venv is activated](#creating-a-virtual-environment) and install the backend dependencies using:	
					
`$ pip install -r requirements.txt`

Now start the server using:
					
`$ python main.py`
					
> [!NOTE]
> You may need to use py/python/python3 depending on your installation and the PATH variable

By default the backend server will also serve the frontend. So make sure you have [built the frontend](#building-the-frontend). Now SynthARium should be available on: `http://localhost:8080`.

Alternatively, you can serve the frontend separately using the [frontend development server](#running-in-developer-mode). If you want to do this, change `serve_frontend` to `false` in `backend/config.json`. In this case, the hub should be available on: `http://localhost:3000`.

If everything worked you should be able to see the following screen with the experimental sessions loaded:
![Frontend Home Screen](./images/FrontendHome.png) 

These were the basics of setting up SynthARium. If you want to go further and also let other users from outside of your network access the hub then have a look at [hosting](./Hosting). To get an overview of all config options you have when setting up the hub, look at the [configuration page](./Configuration).

If you just want to try everything out you can continue with [running an experiment](#running-an-experiment).

### Building OpenFace for AU Filter

If you intend to use the OpenFace AU filter for your experiments, then you must install the OpenFace project. There are two varieties of AU filters: real-time and async. The real-time filter displays the Action Unit values in the video stream and uses ZeroMQ as the communication channel between the hub and OpenFace. The async filter processes all frames into Action Unit values asynchronously so it doesn't show in the video stream and it uses RabbitMQ.

#### Real-Time
1. Install [cppzmq](https://github.com/zeromq/cppzmq).
2. Install OpenFace by cloning the project from the forked github [here](https://github.com/TUMFARSynchrony/experimental-hub-openface/tree/aykut-optimization) and this exact branch. Then follow the steps from the official documentation of [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki).

#### Async
1. Install [rabbitmq](https://rabbitmq.com/download.html).
2. Install [rabbitmq-c](https://github.com/alanxz/rabbitmq-c)
3. Install OpenFace by cloning the project from the forked github [here](https://github.com/TUMFARSynchrony/experimental-hub-openface/tree/aykut-norma-optimization) and this exact branch (different from the real-time). Then follow the steps from the official documentation of [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace/wiki).
