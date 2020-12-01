# Header

Header (navbar) element to display at top of page. Will have related components Header.Left, Header.Center, Header.Right which organize content. Children take prop collapsing to specify which segments hide when collapsed.

## Example Use

``` javascript
<Header collapse="800px">
  <Header.Left>
    ...
  </Header.Left>
  <Header.Center>
    ...
  </Header.Center>
  <Header.Right>
    ...
  </Header.Right collapsing>
</Header>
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
<td>Fixed</td>
<td>fixed</td>
<td>boolean</td>
<td>If true, fix header to top of viewport</td>
</tr>

<tr>
<td>collapse</td>
<td>collapse="x px"</td>
<td>string</td>
<td>Breakpoint at which to collapse header content.</td>
</tr>

</tbody>
</table>

## Expected behaviours in progressive enhancements

### HTML
- it displays all content (collapsing or otherwise) linearly.

### HTML + CSS
- it applies the theme styles and allows for collapsable menu using the [checkbox hack](https://css-tricks.com/the-checkbox-hack/)

### HTML + CSS + JS
- No additional functional requirements.

