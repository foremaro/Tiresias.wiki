#Welcome to  the Tiresias wiki!

## TODO:
* Handle log in/out
    * Un-comment existing code for user class, register view
    * Integrate dbo.users table or rename ASP.NET table
* Add search bars to Latest Entries and Works sections
* Remove unnecessary column names from Views, i.e. work_id, submission_id, etc
* Add client-side scripting (AngularJS) to CRUD functions and form validation
* Add TinyMCE richtext editor to blog section
    * https://www.tinymce.com/ 
* Handle exceptions
* Add tooltip/instructions to Create Views
* Add multiple authors/translators inputs to works/latest entries(submissions)
* Change verbiage to reflect GVSU Departments of Classics and CIS, as well as the “Society for Classical Studies Committee for the Translation of Classical Authors”. 


## How it Works
When a submission is entered, it is displayed in the Approvals section under Admin. When approved, the "work" that is entered in created as a record (if it does not exist already) into the database an the submission then appears in the Latest Entries section. 
    * Within this submission, if a translator or author name does not exist in the DB, a new record will be inserted along with the metadata pertaining to the submission.

The blog content is stored in the DB currently and is not formatted for webpages at the moment. This will be fixed when TinyMCE is added to the solution. 

