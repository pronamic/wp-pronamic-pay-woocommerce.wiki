To create an order with certain payment providers, such as Mollie, the VAT rate must sometimes be passed on per payment line. WooCommerce has a complex tax system where multiple rates per order item are possible. The Pronamic Pay core library currently has no support for this. And many payment providers that we integrate with do not support this either. That's why for now we only set a percentage if there is only one rate. If there are multiple tax rates, we leave the percentage undefined. The official Mollie for WooCommerce plugin does this in a different way, they calculate the percentage based on the item price and the tax amount.

```php
<?php

    /**
     * Calculate item tax percentage.
     *
     * @since  1.0
     * @access private
     *
     * @param  WC_Order_Item  $cart_item Cart item.
     * @param  object $product   Product object.
     *
     * @return integer $item_vatRate Item tax percentage formatted for Mollie Orders API.
     */
    private function get_item_vatRate($cart_item, $product)
    {
        if ($product && $product->is_taxable() && $cart_item['line_subtotal_tax'] > 0) {
            // Calculate tax rate.
            $_tax = new WC_Tax();
            $tmp_rates = $_tax->get_rates($product->get_tax_class());
            $item_vatRate = 0;
            foreach ($tmp_rates as $rate) {
                if (isset($rate['rate'])) {
                    if ($rate['compound'] === "yes") {
                        $compoundRate = round($item_vatRate * ($rate['rate'] / 100)) + $rate['rate'];
                        $item_vatRate += $compoundRate;
                        continue;
                    }
                    $item_vatRate += $rate['rate'];
                }
            }
        } else {
            $item_vatRate = 0;
        }

        return $item_vatRate;
    }
```

https://github.com/mollie/WooCommerce/blob/50cc3f848bd1f83b1f31aceb933b9ae78bc09439/src/Payment/OrderLines.php#L310-L343
