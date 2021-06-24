
# WEADS

<h2 align="center">
:computer:Web-Based Engineering + Data Science Application 
</h2>

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

- [Context](#context)
- [Objective](#objective)
- [Development Setup](#development-setup)
- [Demo](#demo)
- [Features](#features)
- [Feedback](#feedback)


<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Context

The current engineering R&D process is littered with engineers and data scientists that are working in different ways to accomplish the same tasks. Sometimes, if not most times, they reinvent the wheel to accomplish design tasks, such as microphone testing methodology.
To streamline the R&D process, this application will allow engineers to share their workflow and process, while at the same time standardizing the reporting and disseminating process. This will speed up work by: 
1.	Providing standard-operating-procedures to allow for fast and standardized testing setups.
2.	Large database of all previous testing information and filtering interface for users to quickly find and access pertinent data.
3.	Post-process, display and share information through standardized formats. 
The platform will essentially serve as a social-network and virtual laboratory combination.


## Objective

To develop an engineering and data science tool to facilitate the processing of large amounts of data in very concise and seamless ways. The three main goals are:
1.	Enhance product development with simulation applications that use complex mathematics.
2.	Increase engineer efficiency through applications that store and organize large amounts of data to allow the engineer to access, then display information quickly. 
3.	Create cohesive cross-functional experience through a ‘social-network’ of engineers/data scientists that share and collaborate their work through. 

## Development Setup

In order to run this project you have set up a virtual environment.

- ### Creating a Virtual Environment 
Go and check out [How can you setup up local Virtual Environment.](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)

- ### Installing all the required packages
After setting up Local Virtual Environment, check out the ``requirements.txt`` to install the required packages on the virtual environment.

- ### Setting up Postgre Database
    - Check out the installation guide for [PostgreSQL Database](https://www.microfocus.com/documentation/idol/IDOL_12_0/MediaServer/Guides/html/English/Content/Getting_Started/Configure/_TRN_Set_up_PostgreSQL.html)
    - Name the database as "sound".
    - Create a ``.env`` file in the 'engineer' directory and include the below parameters:
        - ``DEBUG=True``<br>
          ``DB_NAME=sound``<br>
           ``DB_USER=<xxxxxxxx>``<br>
            ``DB_PASS=<xxxxxxxx>``<br>


> **Note: Replace the xxxx with your Postgre UserName & Password**

- ### Running Django application
    ``>> python manage.py makemigrations``

    `` >> python manage.py migrate``

    ``>> python mange.py runserver``

<br>

**Output:** Runs the app in the development mode.

Now you can use the application running on your browser locally

---

## How to use

This is video will show the way how to use this appliaction :point_right: [Video Link](https://www.youtube.com/embed/NwPdwZtK-j8)

---

## Features

GitPoint let's you: :point_down:

* Upload excel files.
* Upload .dat file format.
* Filter and instant access to entire database network.
* Privacy controls for sharing data only within approved groups.
* Instant report generation :page_facing_up:.


## Feedback

Feel free to send us a feedback via [email](mailto:josh@joshlevylabs.com) to help us improve.