CREATE DEFINER=`root`@`localhost` PROCEDURE `sp_insert_product`(
in _name varchar(250),
in _price decimal(10,2),
in _image varchar(250)
)
begin
insert into product(name, price, image) values(_name, _price, _image);
end

CREATE DEFINER=`root`@`localhost` PROCEDURE `sp_update_product`(
in _id int,
in _name varchar(250),
in _price decimal(10,2),
in _image varchar(250)
)
begin
update product
set name = _name, price = _price, image = _image
where id = _id;
end

CREATE DEFINER=`root`@`localhost` PROCEDURE `sp_insert_orders`(
in _order_date datetime,
in _total_price decimal(10,2),
out _order_id int
)
begin
insert into orders(order_date, total_price) values(_order_date, _total_price);
set _order_id = (select id from orders order by id desc limit 1);
end

CREATE DEFINER=`root`@`localhost` PROCEDURE `sp_insert_order_detail`(
in _order_id int,
in _product_id int,
in _quantity int
)
begin
insert into order_detail(order_id, product_id, quantity) values(_order_id, _product_id, _quantity);
end
