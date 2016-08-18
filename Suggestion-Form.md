Part of the process of making the Certifications drafts public is to open them up to public comment and to collect open resources that could be used in the delivery of a certification program.

The [Wordpress published drafts of the Certifications](https://certificates.creativecommons.org/certs/) have on each module page, at the bottom, a Feedback suggestion form (powered by the [Wordpress Gravity Forms plugin](http://www.gravityforms.com)). 

This is the _same_ form, but it will add to each data the certification it is part of, the module, and a URL for the module. All data is stored to the Wordpress database, from which we can export as CSV, and soon, create a browser based tool for the design team to search and find resources ([see a prototype](http://creativecommons.github.io/cc-cert-map/resources.html)).

The one form is designed to collect three different kinds of responses:

* General suggestions for wording and content of a module
* Open licensed resource or links to be used as references for that module
* Ideas for an activity or assessment that could be used to demonstrate proficiency or understanding of a module

The form asks for a name/email (these are stored in a browser cookie so on a next visit they are automatically pre-filled), and radio buttons to define which kind of feedback is being provided:

![Feedback Form](https://github.com/creativecommons/cc-cert-map/blob/master/img/feedback-form.jpg)

Different form fields will appear for each of the three options:

### General Feedback / Wording

![Feedback Form](https://github.com/creativecommons/cc-cert-map/blob/master/img/feedback-form-general.jpg)

### Resource Suggestion 

![Feedback Form](https://github.com/creativecommons/cc-cert-map/blob/master/img/feedback-form-resource.jpg)

### Activity Suggestion 

![Feedback Form](https://github.com/creativecommons/cc-cert-map/blob/master/img/feedback-form-activity.jpg)

After submitting the form, being thanked, and seeing a copy of the information submitted, a site visitor can return to the form and add another.

### Notification / Flow

Gravity Forms has the ability to customize notification of a new form entry based on values of the submitted form. For example, a form submitted from the Library certification can trigger a notification to Kelsey while one from the Education could go to Olga (there is also a possibility to have notifications sent to Slack).

For now, the data is viewed within the Wordpress Dashboard, under Forms, where they can be reviewed like Posts

![Feedback Form](https://github.com/creativecommons/cc-cert-map/blob/master/img/gravity forms.jpg)

Using the option to View, we can copy the information needed to make updates via GitHub

![Feedback Form](https://github.com/creativecommons/cc-cert-map/blob/master/img/gravity-form-data.jpg)

Or all of the current data can be exported as a CSV data file. 

With the form data, a team member might review, create an issue describing the new content, add the content to the appropriate page on GitHub. If they then assign the issue to Alan, he will get a nudge to move it to the Wordpress site.



