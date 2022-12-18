Aşağıdaki sorgu senaryolarını dvdrental örnek veri tabanı üzerinden gerçekleştiriniz.

film tablosunda bulunan filmleri rating değerlerine göre gruplayınız.
film tablosunda bulunan filmleri replacement_cost sütununa göre grupladığımızda film sayısı 50 den fazla olan replacement_cost değerini ve karşılık gelen film sayısını sıralayınız.
3. customer tablosunda bulunan store_id değerlerine karşılık gelen müşteri sayılarını nelerdir?
4. city tablosunda bulunan şehir verilerini country_id sütununa göre gruplandırdıktan sonra en fazla şehir sayısı barındıran country_id bilgisini ve şehir sayısını paylaşınız.

1- SELECT rating FROM film
GROUP BY rating;
![resim_2022-12-18_133051132](https://user-images.githubusercontent.com/94011343/208293399-86bea000-67c7-4aa5-ba58-fa40d32a8c56.png)

2- SELECT replacement_cost, COUNT(replacement_cost) FROM film
GROUP BY replacement_cost
ORDER BY COUNT (replacement_cost) DESC
LIMIT 9;
![resim_2022-12-18_135409789](https://user-images.githubusercontent.com/94011343/208294379-a1001a14-b0ad-458d-a8b5-9d5af2fcd30c.png)

3- SELECT store_id, COUNT(store_id) FROM customer
GROUP BY store_id;
![resim_2022-12-18_135723136](https://user-images.githubusercontent.com/94011343/208294513-9d294224-9af3-49e8-9533-50562e5d2bc7.png)

4- SELECT country_id, COUNT(country_id) FROM city
GROUP BY country_id
ORDER BY COUNT(country_id)DESC
LIMIT 1;
![resim_2022-12-18_140455080](https://user-images.githubusercontent.com/94011343/208294821-900a47a6-c8e4-43cf-aff1-ce3654daa441.png)

