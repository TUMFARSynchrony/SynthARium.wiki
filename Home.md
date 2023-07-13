### **Welcome to the experimental-hub wiki!** 🥳

Glad that you are here! Below you will find a little more about the motivation for the experimental-hub and it's vision. 

## ![Quick Demo](./images/exp-quick-demo.gif)


### What is the Experimental Hub?
A self-hosted video conferencing tool with a researcher workflow for those investigating topics of interpersonal-synchrony, socially adaptive UI's, WebAR filters, (and more) to conduct customizable online experiments with users. 

### Why did we build this? 
During covid, various labs began conducting remote experiments. Different labs had different solutions like using existing tools that weren't built for the researcher workflow or developing their own tools for their unique experimental requirements. The potential opportunity to extend some of these "one off protoype" ideas for remote experiments, and aspects of the tools we were creating, cumulated into the idea for the experimental-hub. 

### When did we make it?
We started with the idea in 2022 and in little over a year, our student led initiative has been able to get this far. Although still a work in progress or in *Alpha*, the main branch is always in a runnable state for you to try out. At the moment it requires a bit of technical setup know-how. You can find [detailed setup instructions here]() or more general set up and running instructions for the [frontend](https://github.com/TUMFARSynchrony/experimental-hub/blob/main/frontend/README.md) and [backend](https://github.com/TUMFARSynchrony/experimental-hub/blob/main/backend/README.md) separately. We are working on making it more accessible to everyone to use but will not be providing the experimental-hub as a service.
We are interested in how your [setup process](https://github.com/TUMFARSynchrony/experimental-hub/discussions/categories/installation-help) went! 

### Who did we build this for? 
Although the initial purpose was for online remote interpersonal synchrony research, our hub can potentially accommodate other HCI, computer vision, and psychology research investigations. So if you are a student or professor in a similar field, we are also building it with you in mind. 
Each experiment you conduct in our platform is a template that can be shared and used in experiments across disciplines. Take a look at any .JSON in [backend/sessions/](https://github.com/TUMFARSynchrony/experimental-hub/tree/main/backend/sessions), which has examples of an experimental template that you can share with colleagues by sharing that file. 



### Where can you use it? 
The tool is open-source and under the GNU General Public License v3.0 license. You can use this tool anywhere or on any computer that is powerful enough to fulfil your experimental needs as most of the computational load from our architecture is designed to be server-side. We plan to continue being able to accommodate OSX, Windows, and Linux OS's and so far, most testing of the hub's frontend has been conducted on chrome browsers. 

# Table of Contents
-   [Project Setup](./Project-Setup)
-   [Usage](./Usage)
-   [Privacy](./Privacy)
-   [Technical Documentation](./Technical-Documentation)
    -   [Backend Architecture](./Backend-Architecture)
    -   [Data Types](./Data-Types)
    -   [Backend API](./Backend-API)
    -   [Connection Protocol](./Connection-Protocol)
    -   [Filters](./Filters)
-   [Testing Tools](./Testing-Tools)
-   [Contributing](./Contributing)
-   [Acknowledgements](./Acknowledgements)
-   [License](./License)
