# Options Rule Configuration screen #

This screen allows you to configure the behaviour of specific active and passive scan rules.

Select any of the listed rows to see details of the specific configuration and to change the associated value. Both individual and all rules can be reset.

The built-in rules include:



<table> 
 <tbody>
  <tr>
   <th>Name</th>
   <th>Default</th>
   <th>Description</th>
  </tr> 
  <tr>
   <td>rules.common.sleep</td>
   <td>15</td>
   <td>The length of time in seconds used for timing attacks.</td>
  </tr> 
  <tr>
   <td>rules.cookie.ignorelist</td>
   <td></td>
   <td>A comma separated list of cookie names. Cookies included in this list will be ignored when scanning for cookie related issues.</td>
  </tr> 
  <tr>
   <td>rules.csrf.ignorelist</td>
   <td></td>
   <td>A comma separated list of identifiers. Any FORMs with a name or ID that matches one of these identifiers will be ignored when scanning for missing Anti-CSRF tokens. Only use this feature to ignore FORMs that you know are safe, for example search forms.</td>
  </tr> 
 </tbody>
</table>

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