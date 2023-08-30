This solution was created to provide users with an estimated 'Time to read' for content in SharePoint modern pages. It is typically used in Intranet based scenarios but can be used on any modern SPO site.

The solution comprises of the following components:

- Power Automate Flow - 'Calculate Time to Read'
- Two supporting columns - 'Time to Read' and 'Time to Read Last Version No'

# Calculate Time to Read Flow

This flow is triggered when a page in the 'Site Pages' library is created or modified. It retrieves the content on the page, converts it to plain text and calculates a time (in minutes) to read the content. The flow then updates the value of the 'Time to Read' and 'Time to Read Last Version No' columns.

The default configuration for the calculation is based on 200 words per minute however this can be changed in the flow itself.

The flow uses the following connectors:

* SharePoint
* Content Conversion

NO premium connectors are used in the flow.

Each SPO site you wish to use this on will need its own flow as each site will have it's own pages library. 

At a high level, the flow does the following:

- Gets versions of the page using the SharePoint REST API.
- Gets the current major version.
- Checks if there is a new major version (only process time to read for new major versions).
- Retrieves the page content using the SharePoint REST API.
- Converts the page content (returned as HTML) to plain text.
- Splits the content by words and creates an array.
- Calculates the length of the array (number of words).
- Calculates the reading time based on an assumption that the average adult reads around 200 words a minute. This number is stored in a variable and can be changed. There is the potential to integrate with a 3rd party REST API/service here if you want to produce a more accurate estimate.
- Updates the value of the 'Time to Read' column with the output of the reading time calculation and 'Time To Read Last Version No' with the latest major version number. 

# Supporting columns

![Time to read columns](https://github.com/alexc-MSFT/spo-timetoread/assets/12395485/d164d4bc-6a09-4ea4-bbb6-f8981fc0eea9)

The supporting columns are used as follows:

### Time to Read

Column Type: Single line of text


Internal Name: TimeToRead

This stores the value (in minutes) that is output from the above flow. It can then be displayed on a page using the 'Page Properties' Web Part. A Single line of text column has been chosen as opposed to a Number in case you wish to change the wording.

### Time to Read Last Version No

Column Type: Single line of text

Internal Name: TimeToReadLastVersionNo

This stores the last major version for the page that the flow processed. This is to ensure that the flow does not process draft versions and does not end up in an infinite loop. 

# Displaying on a page

To display the time to read column value on a page, the 'Page Properties' Web Part is used. You can add this to a page during page creation/editing OR better still, use page templates in SPO and add this Web Part to your templates.

In the example below, I have named the title of the Web Part 'Time to read'.

![Page properties web part](https://github.com/alexc-MSFT/spo-timetoread/assets/12395485/50e820c1-4986-4d8d-acf4-72312d7d8417)
