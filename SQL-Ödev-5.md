Aşağıdaki sorgu senaryolarını dvdrental örnek veri tabanı üzerinden gerçekleştiriniz.

film tablosunda bulunan ve film ismi (title) 'n' karakteri ile biten en uzun (length) 5 filmi sıralayınız.
film tablosunda bulunan ve film ismi (title) 'n' karakteri ile biten en kısa (length) ikinci(6,7,8,9,10) 5 filmi(6,7,8,9,10) sıralayınız.
customer tablosunda bulunan last_name sütununa göre azalan yapılan sıralamada store_id 1 olmak koşuluyla ilk 4 veriyi sıralayınız.

1- SELECT * FROM film
WHERE title LIKE ('%n')
ORDER BY length DESC
LIMIT 5;
![resim_2022-12-17_134308900](https://user-images.githubusercontent.com/94011343/208237930-0cf15cb9-0b22-466d-aa83-93bdc8806b63.png)

2- SELECT * FROM film
WHERE title LIKE ('%n')
ORDER BY length ASC
OFFSET 5
LIMIT 5;
![resim_2022-12-17_134557875](https://user-images.githubusercontent.com/94011343/208238001-fde69ddc-7144-4735-ae7c-b9ecbf090738.png)

3- SELECT * FROM customer
WHERE store_id =1
ORDER BY last_name DESC
LIMIT 4;
![resim_2022-12-17_134855444](https://user-images.githubusercontent.com/94011343/208238092-29788798-1c3b-43e7-8645-8b2b675e1e10.png)
