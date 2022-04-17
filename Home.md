Welcome to the LearnWebhookTest wiki!

Setup
Using your web browser, sign in to your GitHub account.

Create a new repository by selecting New in the left menu pane. The Create a new repository page appears.

In the Repository name box, enter a meaningful name such as LearnWebhookTest.

Select Public to activate your wiki module, and find it in the menu.

Select Create repository. The Quick setup page appears.

Select the creating a new file link.

In the top menu bar, select Wiki to display the pages in your repository (or repo). A Welcome page appears.

Select Create the first page. The Create new page template appears.

Add some text, and select Save Page. The first page in a Wiki is the Home page.

Add a webhook for the Gollum event
Gollum is the name of a GitHub event that is fired whenever a page in a repository's wiki is created or updated.

On the home page in the Wiki view is a Pages sidebar that lists the pages in your repo. Select Home to display the home page.

On the home page, in the top menu bar, select Settings. The Settings pane appears.

In the Settings sidebar, select Webhooks. The Webhooks pane appears.

On the top right, select Add webhook. GitHub may ask you to confirm your password for GitHub.

On the Webhooks/ Add webhook pane, enter the following values for each setting.

Setting	Value
Payload URL	URL for your Azure function app from the previous exercise. For help see the following note.
Content type	From the dropdown list, select application/json.
Which events would you like to trigger this webhook?	Select Let me select individual events. In the event list that appears, scroll down and select the Wiki checkbox. Make sure no other checkboxes are selected.
Active	Checked.
