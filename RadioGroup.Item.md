# RadioGroup.Item

A child radio button for a RadioGroup component.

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
<td>Label to apply to the radio button</td>
</tr>

<tr>
<td>Disabled</td>
<td>disabled</td>
<td>string</td>
<td>set true to disable the radio button</td>
</tr>
</tbody>
</table>

## Expected behaviours in progressive enhancements

### HTML
- it displays the radio button, and submits data when parent form is submitted.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- Supports custom event handling