# SelectGroup

A grouping component for select options.

## Intended Usage

``` javascript
<SelectGroup name="" title="">
  <SelectGroup.Item label="label1"/>
  <SelectGroup.Item label="label2" selected/>
</SelectGroup>
```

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
<td>Title</td>
<td>title</td>
<td>string</td>
<td>Title to display for the group</td>
</tr>

<tr>
<td>Name</td>
<td>name</td>
<td>string</td>
<td>name to be applied to all child items</td>
</tr>

<tr>
<td>Events</td>
<td>onChange</td>
<td>function</td>
<td>handler for the onChange event</td>
</tr>

<tr>
<td>Disabled</td>
<td>disabled</td>
<td>boolean</td>
<td>Set to true to disable all children</td>
</tr>

</tbody>
</table>

## Expected behaviors in progressive enhancements

### HTML
- it displays the radio select group and submits the form data when the parent form is submitted.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support custom event handlers.


