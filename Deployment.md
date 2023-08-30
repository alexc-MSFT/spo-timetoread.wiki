# Deploying the solution

_Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online and Power Automate. Including optionally how to run PnP PowerShell. It also assumes you have PnP PowerShell installed on your machine. If you don't, simply run the following command from a PowerShell prompt._

`Install-Module PnP.PowerShell`

1. Download the latest release.
2. Add the supporting columns to the 'Site Pages' library directly OR using a Content Type:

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



