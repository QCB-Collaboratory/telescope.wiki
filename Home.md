Welcome to Telescope's Wiki. Here you will find more information about this project.

#### Table of contents

<img align="right" width="100" src="../raw/master/resources/telescope_icon.png">

* What is Telescope?
* Screenshots
* Live demo

### What is Telescope?

Telescope is an open source software for visualizing the status of your jobs on your computing cluster. It uses a secure login protocol, so a password isn't required each time one connects to the cluster. We plan to implement new features, such as ```htop``` for real-time monitoring of your nodes, in the future.


### Screenshots

Telescope uses bootstrap to display information about your job on your browser. For this reason, it is compatible with smaller devices such as smartphones. We are sharing below some screenshots of Telescope running on our controlled server.

<a href="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_fullscreen.png" target="_blank"><img src="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_fullscreen.png" width="400"></a>

Clicking on a job id, you can see information about your job and the current standard output:

<a href="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_jobinfo.png" target="_blank"><img src="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_jobinfo.png" width="400"></a>

If you add a TELESCOPE-WATCH tag anywhere in your script, you can direct Telescope to the right output file:

<a href="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_customfile.png" target="_blank"><img src="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_customfile.png" width="400"></a>

Mobile version:

<a href="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_mobileversion.png" target="_blank"><img src="https://github.com/QCB-Collaboratory/telescope/raw/master/resources/screenshots/Telescope_mobileversion.png" width="400"></a>


### Live-demo

We are setting up a live-demo that should be online by April 6th. This live demo will consist of a Telescope server monitoring jobs in real time in a controlled environment. Although starting new jobs will not be permitted, you will be able to cancel and resubmit previously defined jobs, as well as see partial outputs of current jobs in real time.