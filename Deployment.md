# Deploying the solution

_Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online and Power Automate. Including optionally how to run PnP PowerShell. It also assumes you have PnP PowerShell installed on your machine. If you don't, simply run the following command from a PowerShell prompt._

`Install-Module PnP.PowerShell`

1. Download the [latest release](https://github.com/alexc-msft/spo-timetoread/releases/tag/Latest).
2. Add the supporting columns to the 'Site Pages' library directly OR using a Content Type:


***


Internal name: TimeToRead

Display name: Time To Read

Type: Single line of text


***


Internal name: TimeToReadLastVersionNo

Display name: Time To Read Last Version No

Type: Single line of text


***

3. Create a new page to use as a template OR edit an existing page template.
4. Add a 'Page Properties' Web Part to the page and configure it to show the 'Time to Read' property. Customize the title of the Web Part accordingly e.g. 'Time to read'.

![Page properties web part](https://github.com/alexc-MSFT/spo-timetoread/assets/12395485/a58dd181-4166-4e15-903b-a6ec72b002b8)

5. Save the page as a template/update your existing template.
6. Import the flow into your Power Automate environment and connect the data connections.
7. Open the flow in edit mode (there are a few variables/actions to update).
8. Update the trigger 'Site Address' to the URL of your SharePoint site.
9. Update the 'SiteURL' variable value to the URL of your SharePoint site. 
10. Update the value of the 'WordsPerMinute' variable (Optional) - this value is used to calculate the time to read the content. Default assumes 200 words per minute. 

![Updating flow actions](https://github.com/alexc-MSFT/spo-timetoread/assets/12395485/6f5d7920-0e3d-4bc6-a879-b95f13df82f4)

11. Create a new page (or modify an existing page that uses your template), add some content and save/publish the page.
12. Wait for the flow to run, refresh your page and watch the Time to read appear.

## Hiding the columns (Optional)

You may wish to hide the 'Time to Read' and 'Time to Read Last Version No' columns so that users cannot manually change the values. By default, a user would be able to change these values through the 'Page Details' pane or through the edit form in the Site Pages library.

You can hide the fields from the View and Edit forms using PnP PowerShell. For more details refer to this useful blog post - https://www.sharepointdiary.com/2016/04/sharepoint-online-hide-column-using-powershell.html. 




