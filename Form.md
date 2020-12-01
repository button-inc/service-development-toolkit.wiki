# Form

Form element to wrap around inputs.

<table>
<tbody>
<tr>
  <th>Group</th>
  <th>Prop</th>
  <th>Type</th>
  <th>Description</th>
</tr>

<tr>
<td>action</td>
<td>action</td>
<td>string</td>
<td>Action attribute to pass to form</td>
</tr>

<tr>
<td>method</td>
<td>method</td>
<td>string</td>
<td>method attribute to pass to form</td>
</tr>

<tr>
<td>Events</td>
<td>onSubmit</td>
<td>function</td>
<td>onSubmit event handler</td>
</tr>

</tbody>
</table>


## Expected behaviours in progressive enhancements

### HTML
- it submits contained form data when submit event is triggered.

### HTML + CSS
- it applies the theme styles; no additional functional enhancement.

### HTML + CSS + JS
- it support `onSubmit` event to add extra logic when submitting the form.