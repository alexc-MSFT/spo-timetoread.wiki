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

