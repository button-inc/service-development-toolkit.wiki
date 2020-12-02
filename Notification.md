# Notification

A notification to display information to the user.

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
<td>Closable</td>
<td>closable</td>
<td>boolean</td>
<td>Includes a clickable icon to close message</td>
</tr>


<tr>
<td rowspan="7">Variants</td>
<td>primary</td>
<td rowspan="7">boolean</td>
<td rowspan="7">Styling options</td>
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
<td>hint</td>
</tr>

</tbody>
</table>

## Accessibility
- Consider [alert role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_alert_role) when implementing, and whether we should apply it to this component or maybe split the component into a custom alert and message.

## Expected behaviors in progressive enhancements

### HTML
- it displays the contents of the message

### HTML + CSS
- it applies the theme styles and allows for closing the element.

### HTML + CSS + JS
- It is removed from page when closed.