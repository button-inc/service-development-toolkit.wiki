# Link

Component to link to other pages/anchors.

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

<tr>
<td>URL</td>
<td>href</td>
<td>string</td>
<td>URL to redirect to when clicked.</td>
</tr>

<tr>
<td>functionality</td>
<td>preventDefault (for next apps)</td>
<td>boolean</td>
<td>For frameworks handling routing through their own internal functionality, disable the linking from anchor tag to prevent page reload.</td>
</tr>

<tr>
<td rowspan="7">Variants</td>
<td>primary</td>
<td rowspan="7">boolean</td>
<td rowspan="7">Options for custom styling.</td>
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

</tbody>
</table>


## Expected behaviours in progressive enhancements

### HTML
- it redirects to the given url.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- It supports SPA redirecting for nextjs