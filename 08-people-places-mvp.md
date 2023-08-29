[ EDITING ]
# Review
In the previous sessions, we created model, view, and wrapper scripts that work together (because of the controller!) to deliver a dynamic HTML page to the user that includes a list of titles. We also created an “index” or home page that users land on, navigation links for our featured modules, and CSS to style the HTML pages.

## Yet another acronym - MVP

With this framework in place, we can begin to develop features into their “minimum viable product” or MVP form. MVP is a project management term popularized by product managers in the enterprise software field. The idea is that some software products should be built iteratively, with each successive phase of work bringing new value to an already functional product. While the enterprise software approach primarily prefers this for financial reasons, it can be a useful model for humanists because it allows you to troubleshoot as a user of your application. This makes sense because in most cases, you are your own audience. If something doesn’t work well for you, the sooner you can iterate and improve on it, the better.

How do we conceptualize “minumum” and “viable” for this project? This is completely up to each project's own standards: if you plan to make your MVP available to the public, those two terms will have a significantly different threshold for acceptability. If, like us, you plan to make it available only to your first users (yourself and a team member or colleague), the standards are low. For our project, it was the stage at which a user could reasonably answer a simple research question related to that feature using the web interface. For example, “does the corpus include reference to Charles Dickens?” can be answered after this stage because we developed a feature that exposes the prosipography. 

In this stage, you will create the MVP for two new features that will eventually contribute to our map visualization and prosipography reading annotations in the final product. By developing the model to source, format, and display the information in the `persons.xml` and `places.xml` data files, we are creating the first usable resource on our way to creating advanced features that support research objectives.

# Goals
- Create human-readable tables to display prosopography and gazetteer data
- Learn `typeswitch`, an XQuery expression used in many of the *view* modules in this application

# Building the model

# Building the views
## *typeswitch*



Models: people and places MVP
Create module files people.xql and places.xql
Create view files for people.xql and places.xql
Edit template to add nav menu links
Development challenge: how should we address gaps in data?
Typeswitch

concepts to review:
- using the model namespace
- using the existing pipeline to create new web pages within the app

concepts to introduce:
- what is MVP? where does the idea come from?
- how should I conceptualize the minimum viable version of my “features”
- typeswitch