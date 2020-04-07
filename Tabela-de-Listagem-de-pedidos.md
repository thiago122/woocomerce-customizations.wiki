Adicionar uma coluna 


```php
add_filter('manage_edit-shop_order_columns', 'ts_add_order_items_column' );
function ts_add_order_items_column( $order_columns ) {
    $order_columns['order_products'] = "Minha coluna";
    return $order_columns;
}
```

Adicionar conteúdo no item da coluna

```php
add_action( 'manage_shop_order_posts_custom_column' , 'ts_order_items_column_content' );
function ts_order_items_column_content( $colname ) {
 
    // Se for a coluna 
    if( $colname == 'minha_coluna' ) {
        echo 'Conteúdo da minha coluna';
    }
 
}

```