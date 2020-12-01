# RadioGroup

A grouping component for radio buttons.

## Intended Usage

``` javascript
<RadioGroup name="" title="">
  <RadioGroup.Item label="label1"/>
  <RadioGroup.Item label="label2" />
</RadioGroup>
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
<td>name to be applied to all children checkboxes</td>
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

## Accessibility
- Grouped inputs should use a [fieldset](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset) with the title appearing in the legend

## Expected behaviours in progressive enhancements

### HTML
- it displays the radio button group, and submits the formdata when parent form is submitted.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support `onChange` event handlers.