# Input

Input element. Element passes on HTML attribute props, such as maxlength.

<table>
<tbody>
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
<td rowspan="2">boolean</td>
<td>Component takes 100% of parent height</td>
</tr>

<tr>
<td>full-width (non-themable)</td>
<td>Component takes 100% of parent width</td>
</tr>


<tr>
<td rowspan="6">Types</td>
<td>email</td>
<td rowspan="6">boolean</td>
<td rowspan="6">Type of input to allow</td>
</tr>

<tr>
<td>url</td>
</tr>

<tr>
<td>number</td>
</tr>

<tr>
<td>password</td>
</tr>

<tr>
<td>tel</td>
</tr>

<tr>
<td>text (default)</td>
</tr>

<tr>
<td>Disabled</td>
<td>disabled</td>
<td>boolean</td>
<td>Disable input</td>
</tr>

<tr>
<td>Label</td>
<td>label</td>
<td>string</td>
<td>Label for input element</td>
</tr>

<tr>
<td>Name</td>
<td>name</td>
<td>string</td>
<td>Name for input element</td>
</tr>

<tr>
<td>Events</td>
<td>onChange</td>
<td>function</td>
<td>onChange event handler.</td>
</tr>

</tbody>
</table>


## Expected behaviours in progressive enhancements

### HTML
- Input falls back to a working textual input.

### HTML5
- Input includes HTML5 validations on front-end for given type.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support `onChange` event handling.