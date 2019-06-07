# Encode / Decode / Hash dialog #

This allows you to encode, decode or hash text.

## Common fields ##

The dialog has one field that is common to all of the tabs:

### Text to be encoded/decoded/hashed ###

This field is for the text that you want to be encoded, decoded or hashed.
If any text is selected when the dialog is invoked then it will be put in this field. The other fields will be updated dynamically if you change the text


## Encode tab fields ##

This tab has the following fields:

### Base 64 Encode ###

This read only field will be updated with the base 64 encoding of the text you enter.

### URL Encode ###

This read only field will be updated with the URL encoding of the text you enter.

### ASCII Hex Encode ###

This read only field will be updated with the ASCII hex encoding of the text you enter.

### HTML Encode ###

This read only field will be updated with the HTML encoding of the text you enter. For example, the text `"piñata"` would be encoded as `"piñata"`.

### JavaScript Encode ###

This read only field will be updated with the escaped JavaScript literals of the text you enter. For example, the text `"2￠"` would be encoded as `\"2\uFFE0\"`.

## Decode tab fields ##

This tab has the following fields:

### Base 64 Decode ###

This read only field will be updated with the base 64 decoding of the text you enter.
If there is no valid decoding then the field will be disabled.

### URL Decode ###

This read only field will be updated with the URL decoding of the text you enter.

### ASCII Hex Decode ###

This read only field will be updated with the ASCII hex decoding of the text you enter.
If there is no valid decoding then the field will be disabled.

### HTML Decode ###

This read only field will be updated with the HTML decoding of the text you enter. For example, the text `"piñata"` would be decoded as `"piñata"`.

### JavaScript Decode ###

This read only field will be updated with the unescaped JavaScript literals of the text you enter. For example, the text `\"2\uFFE0\"` would be decoded as `"2￠"`.

## Hash tab fields ##

This tab has the following fields:

### SHA1 Hash ###

This read only field will be updated with the SHA1 hash of the text you enter.

### MD5 Hash ###

This read only field will be updated with the MD5 hash of the text you enter.

## Illegal UTF-8 ##

This tab has the following fields:

### 2 byte ###

This read only field will be updated with an illegal UTF-8 character sequence with 2 bytes.

### 3 byte ###

This read only field will be updated with an illegal UTF-8 character sequence with 3 bytes.

### 4 byte ###

This read only field will be updated with an illegal UTF-8 character sequence with 4 bytes.

## Unicode ##

This tab has the following fields:

### Escaped Text ###

This read only field will be updated with escaped Unicode characters. For example, the text `Açores` would be encoded as `%u0041%u00e7%u006f%u0072%u0065%u0073`.

### Unescaped Text ###

This read only field will be updated with the unescaped Unicode characters. For example, the text `%u0041%u00e7%u006f%u0072%u0065%u0073` would be decoded as `Açores`.

## Accessed via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuEdit" rel="nofollow">Top level Edit menu</a></td>
   <td>'Encode/Decode/Hash...' menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsBreak" rel="nofollow">Break tab</a></td>
   <td>'Encode/Decode/Hash...' right click menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsRequest" rel="nofollow">Request tab</a></td>
   <td>'Encode/Decode/Hash...' right click menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsResponse" rel="nofollow">Response tab</a></td>
   <td>'Encode/Decode/Hash...' right click menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsSpider" rel="nofollow">Spider tab</a></td>
   <td>'Encode/Decode/Hash...' right click menu item</td>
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