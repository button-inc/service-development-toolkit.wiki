# Checkbox

Checkbox can be used as standalone or a child of a checkbox group (interchangeable with Checkbox.item)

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
<td>Label</td>
<td>label</td>
<td>string</td>
<td>label for the checkbox</td>
</tr>

<tr>
<td>Value</td>
<td>value</td>
<td>string</td>
<td>value for the checkbox</td>
</tr>

<tr>
<td>Name</td>
<td>name</td>
<td>string</td>
<td>name for the checkbox</td>
</tr>

<tr>
<td>Disabled</td>
<td>disabled</td>
<td>boolean</td>
<td>disable checkbox</td>
</tr>

</tbody>
</table>

## Expected behaviours in progressive enhancements

### HTML
- it displays the checkbox and submits the form data when the parent form is submitted.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support custom event handlers.