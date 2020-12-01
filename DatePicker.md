# DatePicker

Input to select a date.

<table>
<body>
<tr>
  <th>Group</th>
  <th>Prop</th> 
  <th>Type</th>
  <th>Description</th>
</tr>

<tr>
<td rowspan="7">Sizes</td>
<td>mini</td>
<td rowspan="7">boolean</td>
<td rowspan="7">Sizing options intended to modify font-size and padding</td>
</tr>

<tr>
<td>tiny</td>
</tr>

<tr>
<td>small</td>
</tr>
<tr>
<td>medium</td>
</tr>
<tr>
<td>large</td>
</tr>
<tr>
<td>big</td>
</tr>
<tr>
<td>huge</td>
</tr>

<tr>
<td rowspan="2">Proportion</td>
<td>full-height (non-themable)</td>
<td>boolean</td>
<td>Component takes 100% of parent height</td>
</tr>

<tr>
<td>full-width (non-themable)</td>
<td>boolean</td>
<td>Component takes 100% of parent width</td>
</tr>

<tr>
<td>Disabled</td>
<td>disabled</td>
<td>boolean</td>
<td>Set true to disable component</td>
</tr>

</tbody>
</table>

## Expected behaviours in progressive enhancements

### HTML
- it displays a text input to enter the date.

### HTML5
- it displays an html5 date input

### HTML + CSS
- it applies the theme styles. Allows for customization of html5 datepicker styles.

### HTML + CSS + JS
- (TBD) may want to re-use custom date-picker for library when full functionality available.
