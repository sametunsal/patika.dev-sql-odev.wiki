1- SELECT country.country, city.city FROM country
INNER JOIN city ON country.country_id=city.country_id;

2- SELECT payment.payment_id, customer.first_name, customer.last_name FROM customer
INNER JOIN payment ON customer.customer_id= payment.customer_id;

3- SELECT rental.rental_id, customer.first_name, customer.last_name FROM rental
INNER JOIN customer ON rental.customer_id=customer.customer_id;