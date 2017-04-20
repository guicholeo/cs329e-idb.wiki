For Phase III of the project, we restructured our backend using Flask. [What is Flask?] To do so, we hewed closely to Ryan Fuller’s tutorial. Flask is typically used to standardize the layout of a page, passing dynamic data to a static template. 

The upside of Flask, when used as intended, is that it allows you to create a dynamic set of pages from a static template. You can pass a dictionary of data (which you populate beforehand using API calls or database queries) to a single template file. In our case, however, since we’re not using API calls, the point of using Flask was more to familiarize us with the process involved in setting up a professional, dynamic website with many pages. So rather than having a single template to which we passed dynamic data, we continued hard-coding one HTML file per page, using Flask simply to change the URL to route to them. 

To restructure our backend using Flask, we followed these steps:

**PART ONE: RESTRUCTURE THE REPO**

**1. Restructure the repo.** Our main folder had previously consisted of several folders and a bunch of loose files. It now consists of two folders: Templates, which stores our hard-coded HTML pages; and Static, which holds our supplementary files like images, Javascript, and CSS. 

**PART TWO: ESTABLISH A VIRTUAL ENVIRONMENT**

Using a virtual environment allowed us to safely use Flask without worrying about interrupting our personal computers' Python installations. This step can be broken down into three parts, each of which takes place in Terminal.

**2. Install the virtual environment.** In Terminal, we entered `pip install virtualenv`.

**3. Create the virtual environment inside a cloned copy of the repo.** In Terminal, we first entered `cd cs329e-idb`, and then `virtualenv venv`.

**4. Activate the virtual environment.** In Terminal, we entered `source venv/bin/activate`.  


