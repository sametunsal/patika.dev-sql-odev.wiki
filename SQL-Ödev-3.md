1.country tablosunda bulunan country sütunundaki ülke isimlerinden 'A' karakteri ile başlayıp 'a' karakteri ile sonlananları sıralayınız.
2.country tablosunda bulunan country sütunundaki ülke isimlerinden en az 6 karakterden oluşan ve sonu 'n' karakteri ile sonlananları sıralayınız.
3.film tablosunda bulunan title sütunundaki film isimlerinden en az 4 adet büyük ya da küçük harf farketmesizin 'T' karakteri içeren film isimlerini sıralayınız.
4.film tablosunda bulunan tüm sütunlardaki verilerden title 'C' karakteri ile başlayan ve uzunluğu (length) 90 dan büyük olan ve rental_rate 2.99 olan verileri sıralayınız.

1- SELECT * FROM country
WHERE country LIKE 'A%a';
![resim_2022-12-15_180059584](https://user-images.githubusercontent.com/94011343/207894096-87929071-2237-4563-8b35-9f118d257611.png)

2- SELECT * FROM country
WHERE country LIKE '%_____n';
![resim_2022-12-15_180324111](https://user-images.githubusercontent.com/94011343/207894650-e5a8b0d1-6c32-46a4-bcb3-9dde54891f58.png)

3- SELECT * FROM film
WHERE title ILIKE '%T%T%T%T%';
![resim_2022-12-15_181658113](https://user-images.githubusercontent.com/94011343/207897742-6bfc23e2-5746-4d70-95d4-3d46adfa3438.png)

4-SELECT * FROM film
WHERE title LIKE 'C%' AND length >90 AND rental_rate =2.99;
![resim_2022-12-15_181901057](https://user-images.githubusercontent.com/94011343/207898217-80a226af-4ce1-40a5-a5b7-c43ea9c6efdd.png)

