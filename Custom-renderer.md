This tutorial describes how to override a table header cell renderer.

Let's take our simple [[quick start]] example and add some custom rendering to it.

```java
JBroTable table = new JBroTable( data );

table.getTableHeader().getUI().setCustomRenderer( new CustomTableHeaderRenderer() {
  @Override
  public Component getTableCellRendererComponent( Component originalComponent, JBroTable table, Object value, boolean isSelected, boolean hasFocus, boolean isDragged, int row, int viewColumn, int modelColumn, IModelFieldGroup dataField ) {
    return originalComponent;
  }
} );
```

After the creation of a table, we obtain table header and its UI object. Then we set a custom renderer. Only one method needs to be implemented.

`originalComponent` is a cell component returned by an underlying Look & Feel renderer. We may modify and return it, or we may return another component.

__Warning:__ the original component is often shared by L&F renderer among all cells in a scope of each header row. So, changes of properties of this component for one cell would affect other cells rendering in this row. To avoid this, we need to reset changed properties for each cell. For example, if one cell needs to have a bold caption then other cells should set a plain font.

`dataField` is the column object of table model. It has `identifier` and `caption` properties. These can be used to determine the behavior of rendering (e. g., show red caption for a field called `IMPORTANT`).

Let's add some changes to our renderer:

```java
@Override
public Component getTableCellRendererComponent( Component originalComponent, JBroTable table, Object value, boolean isSelected, boolean hasFocus, boolean isDragged, int row, int viewColumn, int modelColumn, IModelFieldGroup dataField ) {
  if ( dataField == null || !( originalComponent instanceof JLabel ) )
    return originalComponent;
  JLabel ret = ( JLabel )originalComponent;
  ret.setHorizontalAlignment( "LAST_NAME".equals( dataField.getIdentifier() ) ? SwingConstants.RIGHT : SwingConstants.LEFT );
  ret.setFont( ret.getFont().deriveFont( "NAME".equals( dataField.getIdentifier() ) ? Font.BOLD : Font.PLAIN ) );
  return ret;
}
```

Here we align `Last name` caption to the right side while all other captions would stay at the left side. The caption of a column group `Name` would be bold, all other captions are written using plain font.

![Resulting table](https://github.com/Qualtagh/JBroTable/raw/master/github/tutorials/custom-renderer0.png)

How about changing a background of a cell with keeping L&F style (like gradient background)? It's possible to achieve by using a half-transparent layer over the cell.

```java
final JPanel p = new JPanel( new GridLayout( 1, 1 ) ) {
  @Override
  public void paint( Graphics g ) {
    super.paint( g );
    g.setColor( new Color( 220, 50, 50, 50 ) );
    g.fillRect( 0, 0, getWidth(), getHeight() );
  }
};
```

This panel draws itself and its children first and then adds a half-transparent red rectangle at the top. We should return this panel instead of `originalComponent`:

```java
@Override
public Component getTableCellRendererComponent( Component originalComponent, JBroTable table, Object value, boolean isSelected, boolean hasFocus, boolean isDragged, int row, int viewColumn, int modelColumn, IModelFieldGroup dataField ) {
  if ( dataField == null || !( originalComponent instanceof JLabel ) )
    return originalComponent;
  JLabel ret = ( JLabel )originalComponent;
  String fieldName = dataField.getIdentifier();
  ret.setHorizontalAlignment( "LAST_NAME".equals( fieldName ) ? SwingConstants.RIGHT : SwingConstants.LEFT );
  ret.setFont( ret.getFont().deriveFont( "NAME".equals( fieldName ) ? Font.BOLD : Font.PLAIN ) );

  ret.setOpaque( !"USER_ID".equals( fieldName ) );
  if ( "USER_ID".equals( fieldName ) ) {
    if ( ret.getParent() != p )
      p.add( ret );
    return p;
  }
  return ret;
}
```

Also, Windows L&F resets the `opaque` property of the cell components, so we need to set it to `false`, otherwise L&F gradient background won't be visible. It seems like other L&Fs don't need it.

![Resulting table](https://github.com/Qualtagh/JBroTable/raw/master/github/tutorials/custom-renderer1.png)

[Full source code](https://github.com/Qualtagh/JBroTable/blob/master/test/io/github/qualtagh/swing/table/tutorial/CustomRenderer.java) of this tutorial.