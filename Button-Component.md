### Button

<table>
<body>
<tr>
  <th>Group</th>
  <th>Prop</th>
  <th>Description</th>
</tr>

<tr>
<td rowspan="7">Sizes</td>
<td>mini</td>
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
<td rowspan="7">Variants</td>
<td>primary</td>
<td rowspan="7">Styling options to convey button type</td>
</tr>

<tr>
<td>secondary</td>
</tr>

<tr>
<td>info</td>
</tr>
<tr>
<td>warning</td>
</tr>
<tr>
<td>danger</td>
</tr>
<tr>
<td>success</td>
</tr>

<tr>
<td>outline</td>
</tr>

<tr>
<td rowspan="2">Proportion</td>
<td>full-height (non-themable)</td>
<td>Occupy 100% of parent height</td>
</tr>

<tr>
<td>full-width (non-themable)</td>
<td>Occupy 100% of parent width</td>
</tr>

<tr>
<td rowspan="2">Events</td>
<td>onClick</td>
<td>callback function for onclick event</td>
</tr>

<tr>
<td>standalone=({key='', value=''})</td>
</tr>


<tr>
<td>Disabled</td>
<td>disabled</td>
<td>disable button</td>
</tr>

</tbody>
</table>

## Expected behaviours in progressive enhancements
- In order to make buttons actionable without javascript available, the default button type is `submit` unless set to others explicitly.

### HTML
- it submits the form data when being used in a form along with other input components.
- it also supports `standalone` option to invoke any backend action; if this option is enabled, it will wrap the button with a form element and a hidden input element to include the `key` and the `value` of the key, which can be passed onto the backend to use.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support `onClick` event to add extra logic before submitting the form or communicate backend API.
- In case of submitting form data via API on `onClick` event the form component is responsible for cancelling the default behaviour.