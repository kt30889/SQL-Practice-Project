--creating database  
CREATE DATABASE Onlinebookstore;

create table books (
Book_ID serial primary key,
Title varchar(50),
Author varchar(50),
Genre varchar(50),
Published_Year int,
Price numeric(10,2),
Stock int)
;
create table customers (
Customer_ID int primary key,
Name varchar(50),
Email varchar(50),
Phone varchar(15),
City varchar(50),
Country varchar(150)
);
create table Orders (
Order_id serial primary key,
Customer_id int references customers(Customer_ID),
Book_id int references books(Book_ID),
Order_Date date,
Quantity int,
Total_Amount numeric(10,2)
);


select * FROM books;
select * FROM customers;
select * FROM orders;

-- retrive all books in the "Fiction" genre:

select * from books
where Genre = 'fiction' 
;

-- Find books published after the year 1950:

select *  from books 
where Published_Year > 1950 
 ; 
 -- list all the cust. from the canada:
  
  select * from customers
  where  Country = 'Canada'
  ;
 
 -- show orders placed in nov 2023:
  
  select * from orders
  where Order_Date >= '2023-11-01'
   and  Order_Date < '2023-12-01'
   order by Order_Date asc
  ;
  
   -- show TOTAL order placed in nov 2023:
   
   SELECT COUNT(*) AS total_orders
FROM orders
WHERE Order_Date >= '2023-11-01'
  AND Order_Date < '2023-12-01'
  ;
  
  -- retrieve the total stock of books availbale:
   select sum(Stock) from books
   ;
 -- find the most expensive book:
 select * from books
 order by Price desc 
 limit 3
 ;
 
 -- show all customers who ordered more than 1 qiantity of a book:
 
 select * from orders
 where Quantity > 1
 order by Quantity asc
 ;
 
 -- retrive all orders where the total amount exceeds $20:
  select * from orders
 where Total_Amount > 20
 ;
 
 -- List all genres available in the books table: distinct bhi use kr sktr hai
 select count(*), Genre as All_genre from books
 group by Genre  
 ;
-- Find the book with the lowest stock:

select * FROM books
order by Stock asc
limit 10
;
-- calculate the total revenue genereted from all orders:
select sum(Total_Amount) as revenue FROM orders;

-- ADVANCE QUESTIONS  :
-- retrieve the total number of books sold for each genre:
select b.Genre , sum(o.Quantity) as total_books_sold
from orders as o
join books as b on o.Book_id = b.Book_ID
group by b.Genre
;

-- find the average price of books in the "fantasy" genre:

select avg(Price), Genre  FROM books
where Genre = "Fantasy"
 group by Genre 
 ;
 -- list cust. who have placed atleast two orders:
 select count(*) total_order , o.Customer_id , c.name  FROM orders o
 join customers c on
 o.Customer_id = c.Customer_id
 group by o.Customer_id 
 having total_order = 2
  ;
 
 -- find the most frequently ordered book:
 select count(order_id) as frequently , o.Book_id , b.Title
 FROM orders o
 join books b on o.Book_ID = b.Book_ID
 group by Book_id
 order by frequently desc
limit 1 ;
 
 -- show the top 3 most expensive books of ' Fantasy Genre':
 select * FROM books
where Genre = "Fantasy"
order by Price desc
limit 3
;
-- Retrieve the total quantity of books sold by each author:
select count(b.Book_ID) , Author , sum( o.Quantity) as total_quantity
 FROM books b
 join orders o on o.Book_id=b.Book_ID
group by Author

order by total_quantity desc
;
-- list the customers with cities who spent over $30 are located:
select c.Customer_ID  , c.Name , c.City ,sum(o.Total_Amount) total_spent
from customers c
join orders o on o.Customer_id = c.Customer_ID
group by o.Customer_id
having total_spent > 30
order by total_spent 
 ;
 -- list the cities where customers who spent over $30 are located:
 select c.City, sum(o.Total_Amount) total_spent
 from customers c
 join orders o on c.Customer_ID = o.Customer_id
 group by c.City
having total_spent >30
 ;
-- Find the customer who spent the most on ordes:

select  c.Customer_ID , c.Name , sum(o.Total_Amount) total_spent
from customers c 
join orders o on c.Customer_ID = o.Customer_id
group by  c.Customer_ID
order by total_spent desc
limit 1
;
-- calculate the stock remaining after fullfilling all orders:
select  b.Book_ID , b.Title , b.Stock , coalesce(sum(o.Quantity) , 0) as order_quantity,
 b.Stock - coalesce(sum(o.Quantity),0) as remaining_stock
from books b
left join orders o on b.Book_ID= o.Book_id
group by b.Book_ID , b.Title , b.Stock
order by b.Book_ID
;
