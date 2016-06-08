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

