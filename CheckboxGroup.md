# CheckboxGroup

A grouping component for multiple related checkboxes

## Intended Usage

``` javascript
<CheckboxGroup name="" title="">
  <CheckboxGroup.Item label="label1"/>
  <CheckboxGroup.Item label="label2" />
</CheckboxGroup>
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
<td>Disabled</td>
<td>disabled</td>
<td>boolean</td>
<td>disable checkbox group</td>
</tr>

</tbody>
</table>

## Accessibility
CheckboxGroup is intended to be a wrapper element that will use a [fieldset](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset) around the related checkbox elements. This will make it easier for users to group and label related inputs naturally, but will be the same result as using a fieldset along with checkboxes.

## Expected behaviours in progressive enhancements

### HTML
- it displays the checkbox group and submits the form data when the parent form is submitted.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support custom event handlers.