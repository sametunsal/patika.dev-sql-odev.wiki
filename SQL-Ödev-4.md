1- SELECT DISTINCT replacement_cost FROM film;
![resim_2022-12-16_160605716](https://user-images.githubusercontent.com/94011343/208104837-ccf058f0-f1ae-4cf5-a6e8-64b83f91e2e9.png)

2- SELECT COUNT (DISTINCT replacement_cost) FROM film;
![resim_2022-12-16_160703335](https://user-images.githubusercontent.com/94011343/208105000-17b932a6-c8c2-4597-9cdf-2aef4fb7e73b.png)

3- SELECT COUNT (*) FROM film
WHERE title ILIKE ('T%') and rating='G';
![resim_2022-12-16_161026177](https://user-images.githubusercontent.com/94011343/208105563-11591949-0411-49cc-b571-a6696c216ef0.png)

4- SELECT COUNT (*) FROM country
WHERE country LIKE ('_____');
![resim_2022-12-16_161206345](https://user-images.githubusercontent.com/94011343/208105867-af5e9c2b-99be-4647-b019-92ff9bfc7489.png)

5- SELECT COUNT (*) FROM city
WHERE city LIKE ('%R') OR city ILIKE ('%r');
![resim_2022-12-16_161440934](https://user-images.githubusercontent.com/94011343/208106331-f6b56fda-0aae-4ae1-9640-d5be4a63754b.png)


