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

### Listar os produtos na tabela
***
```php
// Referência -> https://rudrastyh.com/woocommerce/columns.html#purchased_products_column
add_filter('manage_edit-shop_order_columns', 'ts_add_order_items_column' );
function ts_add_order_items_column( $order_columns ) {
    $order_columns['produtos_comprados'] = "Produtos comprados";
    return $order_columns;
}

add_action( 'manage_shop_order_posts_custom_column' , 'ts_order_items_column_content' );
function ts_order_items_column_content( $colname ) {
    global $the_order;
 
    if( $colname == 'produtos_comprados' ) {

        $order_items = $the_order->get_items();
 
        if ( !is_wp_error( $order_items ) ) {
            foreach( $order_items as $order_item ) {
 
                echo $order_item['quantity'] .' × <a href="' . admin_url('post.php?post=' . $order_item['product_id'] . '&action=edit' ) . '">'. $order_item['name'] .'</a><br />';
            }
        }
 
    }
 
}

```


