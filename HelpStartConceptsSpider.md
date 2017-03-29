# Spider #

The spider is a tool that is used to automatically discover new resources (URLs) on a particular Site. It begins with a list of URLs to visit, called the seeds, which depends on how the Spider is started. The Spider then visits these URLs, it identifies all the hyperlinks in the page and adds them to the list of URLs to visit and the process continues recursively as long as new resources are found.

The Spider can configured and started using the [Spider dialogue][].

During the processing of an URL, the Spider makes a request to fetch the resource and then parses the response, identifying hyperlinks. It currently has the following behavior when processing types of responses:

#### HTML ####

Processes the specific tags, identifying links to new resources:

 *  Base - Proper handling
 *  A, Link, Area - 'href' attribute
 *  Frame, IFrame, Script, Img - 'src' attribute
 *  Meta - 'http-equiv' for 'location' and 'refresh'
 *  Form - proper handling of Forms with both GET and POST method. The fields values are generated validly, including [HTML 5.0 input types][].
 *  Comments - Valid tags found in comments are also analyzed, if specified in the [Options Spider screen][]

#### Robots.txt file ####

If set in the [Options Spider screen][], it also analyzes the 'Robots.txt' file and tries to identify new resources using the specified rules. It has to be mentioned that the Spider does not follow the rules specified in the 'Robots.txt' file.

#### OData Atom format ####

OData content using the Atom format is currently supported. All included links (relative or absolute) are processed.

#### Non-HTML Text Response ####

Text responses are parsed scanning for the URL pattern

#### Non-Text response ####

Currently, the Spider does not process this type of resources.

## Other aspects ##

 *  When checking if an URL was already visited, the behaviour regarding how parameters are handled can be configured on the Spider Options screen.
 *  When checking if an URL was already visited, there are a few common parameters which are ignored: jsessionid, phpsessid, aspsessionid, utm\_\*
 *  The Spider's behaviour regarding cookies is defined by the option present in the *Edit -> Enable Session Tracking* option. If that option is enabled, the Spider will properly handle any cookies received from the server and will send them back accordingly. If the option is disabled, the Spider will not send any cookies in its requests.

The spider is configured using the [Spider Options screen][Options Spider screen].

## See also ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Overview</a></td> 
   <td>for an overview of the user interface</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Features</a></td> 
   <td>provided by ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsSpider" rel="nofollow">Spider Options screen</a></td> 
   <td>for an overview of the Spider Options</td> 
  </tr> 
 </tbody>
</table>


[Spider dialogue]: HelpUiDialogsSpider
[HTML 5.0 input types]: http://www.w3schools.com/html5/html5_form_input_types.asp
[Options Spider screen]: HelpUiDialogsOptionsSpider