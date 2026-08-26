# SELECT FROM
## SELECT * FROM table_name

```sql
select * from public.snack_inventory_demo1;
```

![./src/Pasted image 20260826205207.png]

## SELECT column_name FROM table

```sql
select product_name
from public.snack_inventory_demo1;
```

![[./src/Pasted image 20260826205441.png|293]]

## WHERE

```sql
select * from public.snack_inventory_demo1
where product_name = '咖啡糖';
```

![[./src/Pasted image 20260826205104.png]]

## COUNT(column_name)

```sql
select count(product_name)
from public.snack_inventory_demo1
where product_name = '咖啡糖';
```

![[./src/Pasted image 20260826205712.png|175]]
## distinct

```sql
select count(distinct product_name) from public.snack_inventory_demo1
where product_name = '咖啡糖';
```

![[./src/Pasted image 20260826205753.png|194]]
