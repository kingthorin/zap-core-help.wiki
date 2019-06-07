# Add/Edit Break Point dialog #

This dialogue allows you to add and edit [HTTP break points][].

A break point is defined by the following fields:

 *  **Location** \- where the `String` is checked in the HTTP message: `URL`, `Request Header`, `Request Body`, `Response Header`, or `Response Body`.
 *  **Match** \- how the `String` is interpreted, `Regex` or `Contains`, for regular expression or exact match, respectively, in the `Location`. The regular expression does not need to match the whole content of the `Location`.
 *  **String** \- the string that triggers the break point.
 *  **Inverse** \- if the result of the `Match` should be the inverse.
 *  **Ignore case** \- if the case of the `String` should be ignored.

If you proxy a HTTP message that matches a break point then ZAP will intercept it and allow you to change either the request and/or the response.

**Note:** ZAP will warn and prevent adding break points with a fragment identifier component (`#`), if the break point has match `Contains` and location `URL`. Such break point would not work because the fragment identifier is not sent to the server.

## Accessed via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsHistory" rel="nofollow">History tab</a></td>
   <td>'Break...' right click menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsSites" rel="nofollow">Sites tab</a></td>
   <td>'Break...' right click menu item</td>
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
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialogs</a></td>
   <td>for details of the dialogs or popups </td>
  </tr> 
 </tbody>
</table>


[HTTP break points]: HelpStartConceptsBreakpoints