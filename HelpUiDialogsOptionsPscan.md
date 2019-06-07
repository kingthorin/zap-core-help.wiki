# Options Passive Scan Tags screen #

This screen allows you to configure the [tags][] that are added by the [passive scanner][].

You can add, modify and remove the tags via the appropriate buttons.

## Tag Interpolation ##

In order to allow some flexibility in Tag creation and content it is possible for the user to specify a regular expression with capturing groups which will be used to replace the group identifiers (ex: $1) in the resulting tag.

For example, a tag could be defined as follows:

<table> 
 <tbody>
  <tr> 
   <th>Field</th>
   <th>Value</th>
   <th>Note</th> 
  </tr> 
  <tr> 
   <td>Name:</td>
   <td>Test</td>
   <td>&nbsp;</td> 
  </tr> 
  <tr> 
   <td>Tag:</td>
   <td>$1-SOMETAG</td>
   <td>&nbsp;</td> 
  </tr> 
  <tr> 
   <td>Response Body Regex:</td>
   <td>(\d{3})</td>
   <td>Find strings of 3 numbers, using a capturing group (round brackets).</td> 
  </tr> 
 </tbody>
</table>

**Result:** When 3 digit strings are passively identified in response body content (the regex matches) the messages will be tagged such as "123-SOMETAG", "345-SOMETAG", etc.

## See also ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Overview</a></td>
   <td>for an overview of the user interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Options dialogs</a></td>
   <td>for details of the other Options dialog screens</td>
  </tr> 
 </tbody>
</table>


[tags]: HelpStartConceptsTags
[passive scanner]: HelpStartConceptsPscan