For Phase III of the project, we restructured our backend using Flask. [What is Flask?] To do so, we hewed closely to Ryan Fuller’s tutorial. Flask is typically used to standardize the layout of a page, passing dynamic data to a static template. 

The upside of Flask, when used as intended, is that it allows you to create a dynamic set of pages from a static template. You can pass a dictionary of data (which you populate beforehand using API calls or database queries) to a single template file. In our case, however, since we’re not using API calls, the point of using Flask was more to familiarize us with the process involved in setting up a professional, dynamic website with many pages. So rather than having a single template to which we passed dynamic data, we continued hard-coding one HTML file per page, using Flask simply to change the URL to route to them. 

To restructure our backend using Flask, we followed these steps:

**1. Restructure the repo.** Our main folder had previously consisted of several folders and a bunch of loose files. It now consists of two folders: Templates, which stores our hard-coded HTML pages; and Static, which holds our supplementary files like images, Javascript, and CSS. 

**2. Install, create, and activate a virtual environment.** Using a virtual environment allowed us to safely use Flask without worrying about interrupting our personal computers' Python installations. This step can be broken down into three parts, each of which takes place in Terminal:  
    a. Install the virtual environment, using `pip install virtualenv`  
    b. Create the virtual environment inside our cloned copy of the repo, using `cd cs329e-idb` followed by `virtual env` 
    c. Activate the virtual environment, using `source venv/bin/activate`  


