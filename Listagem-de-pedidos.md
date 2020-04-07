Adicionar uma coluna 

```php
  
add_filter('manage_edit-shop_order_columns', 'ts_add_order_items_column' );
function ts_add_order_items_column( $order_columns ) {
    $order_columns['order_products'] = "Minha coluna";
    return $order_columns;
}


```