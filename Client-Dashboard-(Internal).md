This is a 3 step process to create clients, update basic url information, and then initiate the crawl and scrape.

Step 1: Client Intake View

State 1: Project without associated client:

User selects Add client button

User selects between ‘New Client’ or ‘Existing Client’ radio buttons

If new client selected, user must populate form fields to go to next step

If existing client is selected, user must select client from drop down before going to next page

User selects next

If client is new, create a client in the g5_updatables table and associate the client id and the project id in the clientProjects table

If its an existing client, just associate the client id and the project id in the clientProjects table

State 2: Project with associated client:

When the intake modal is opened, fetch the clients associated to the project

Display a card for each associated client

pre-select the radio button

if the client has a urn, select existing client

if the client has a id property thats not null but no urn select the new client

disable the ability to toggle selection between new / existing client

if the client is associated but not an existing g5 client in the hub (has id but no urn), allow the form fields to be edited

if the client is en existing g5 client (has urn property), disable all fields

Removing a client:

If client does not have a urn, delete client from g5_updatable table

If client does have a urn, remove association from project id

Step 2: Location Intake View

Table with the following headers:

Valid URL: Checkmark or red x based on the existing location url being validated

Location: Location Name - non editable text

URL: Editable text with state management based on it being a valid url

Vendor: text input field, no validation, not required

Client Association: Drop down with a list of associated clients - required

Corporate: Toggle slider. If more than 1 corp is selected, flag the user with a warning

Next button: All urls must be entered and valid and all locations must have a client association selected.

Step 3: Save, Crawl, and Scrape

Text:

THANKS FOR ALL THAT INFORMATION! WE’RE GOING TO USE IT TO DO THE FOLLOWING:

Crawl - We will find all the pages of the sites you specified.

Scrape - We will scrape all the pages we find for relevant information.

*Check back in shortly to review the information we found in our scrape.

Button: Save and start crawl. On click, writes urls to the db which triggers hook to crawl then scrape