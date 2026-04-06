Customer [icon: user, color: blue] {
  customer_id string pk
  Name string
  phone_number string
  email string
  adress string
  createdAt timestamp
}

product [icon:package, color: blue] {
  product_id string pk
  name string
  description string
  category string
  product_type string
  size string
  color string
  condition string
  price string
  createdAt timestamp
}

inventory [icon: storage] {
  inventory_id string pk
  product_id string fk
  quantity_available int
  teamId string
}

orders [icon: package, color: yellow]  {
  order_id string pk
  customer_id string fk
  order_date order_date
  total_amount string
  payment_status string
  shipping_status string
  delivery_adress string
}

payment [icon: money, color: green] {
  shipment_id string pk
  order_id string fk 
  payment_method string
  payment_date date
  status string
}

shipment [icon: package, color: green] {
  shipment_id string pk
  order_id string fk
  courier_name string
  tracking_number string
  shipped_date date
  delivered_date date
status string
}
order_item [icon:packege, color:purple]{
  order_item_id string pk
  order_id string fk
  product_id string fk
  quantity int
  price_at_time string
}

Customer.customer_id < orders.customer_id
orders.order_id < order_item.order_id
product.product_id < order_item.product_id
product.product_id < inventory.product_id
orders.order_id < payment.order_id
orders.order_id < shipment.order_id