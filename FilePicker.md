# FilePicker

Input to select a file. We may want to use a pre-made component when js enabled, and props may need to be updated depending on the component chosen. Can use HTML `<input type="file" />` as fallback.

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
<td>Disabled</td>
<td>disabled</td>
<td>boolean</td>
<td>Disable input</td>
</tr>

</tbody>
</table>

## Expected behaviours in progressive enhancements

### HTML
- it selects a file using HTML file input type

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- TBD, can decide to use an external component for additional interactivity.