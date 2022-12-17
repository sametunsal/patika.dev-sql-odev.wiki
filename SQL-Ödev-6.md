film tablosunda bulunan rental_rate sütunundaki değerlerin ortalaması nedir?
film tablosunda bulunan filmlerden kaç tanesi 'C' karakteri ile başlar?
film tablosunda bulunan filmlerden rental_rate değeri 0.99 a eşit olan en uzun (length) film kaç dakikadır?
film tablosunda bulunan filmlerin uzunluğu 150 dakikadan büyük olanlarına ait kaç farklı replacement_cost değeri vardır?

1- SELECT ROUND(AVG(rental_rate),3) FROM film;
![resim_2022-12-17_143626689](https://user-images.githubusercontent.com/94011343/208239832-65d1b0e5-76c8-4307-aa80-ed8a8c1b8842.png)

2- SELECT COUNT (*) FROM film
WHERE title LIKE ('C%');
![resim_2022-12-17_144447869](https://user-images.githubusercontent.com/94011343/208240186-26072c03-52cf-41f6-ada3-f5434c49c205.png)

3- SELECT MAX(length) FROM film
WHERE rental_rate= 0.99;
![resim_2022-12-17_144725544](https://user-images.githubusercontent.com/94011343/208240292-111f9abc-4ca5-47e5-a930-a4fecb6060e9.png)

4- SELECT COUNT (DISTINCT (replacement_cost))FROM film
WHERE length >150;
![image](https://user-images.githubusercontent.com/94011343/208240442-d61cc522-5bc2-4c63-80db-72907cd80eab.png)
