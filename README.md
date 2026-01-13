# veri-analiz-sql

# E-Commerce Sales Analysis with SQL

SQL ile e-ticaret satış verileri analizi üzerine bir örnek projedir.  
Gerçek iş sorularını yanıtlamak için SQL sorguları yazıldı ve analiz gerçekleştirildi.

sql soru örnekleri ve cevapları 





Create table Customers (
    CustomersID int AUTO_INCREMENT PRIMARY KEY,
    CustomersName VARCHAR(30) NOt null,
    Email varchar (70) not null unique,
    Phone varchar(15) not null,
    Adress text not null,
    Joindate date,
    Age int,
    City varchar(20)
    
);


--Soru 1: Customers tablosundan, yaşları 30'dan büyük olan
-- müşterilerin isimlerini ve yaşlarını listeleyin.

Select CustomerName, Age
 From Customers
 Where Age > 30;


--Soru 2: Customers tablosundan, şehirleri "İstanbul" olan ve 25 yaşından büyük olan
--müşterilerin isimlerini ve şehirlerini listeleyin.
 Select CustomerName, Cİty
 From customers 
 Where City='İstanbul' AND Age>25;


--Soru 3: Customers tablosundan,
--en son kaydedilen 5 müşteri kaydını JoinDate tarihine göre listeleyin.
 Select * 
 from Customers
 Order By Joindate DESC
 Limit 5;

--Soru 4: Customers tablosundan, yaşları 30 ile 40 arasında olan
--müşterilerin isimlerini ve e-posta adreslerini listeleyin.
Select CustomerName ,Email
From CustomersIDWhere Age BETWEEN 30 and 40;

--Soru 5: Customers tablosunda, her şehre ait
--kaç tane müşteri olduğunu öğrenmek için bir sorgu yazın.
Select City, Count(*) AS Customercount
from customers
group by City;

--Soru 6: Customers tablosunda, telefon numarası NULL olan 
--müşterilerin isimlerini ve telefon numaralarını listeleyin.
Select CustomerName,Phone
From Customers
Where phone IS NULL;

--Soru 7: Customers tablosundan, "John" ismine sahip olan 
--müşteri sayısını öğrenmek için bir sorgu yazın.

Select count(*) 
from customers
where customersname='John'


--Soru 8: Customers tablosunda, yaşları 20 ile 40 arasında olan ve şehirleri "Ankara" olan 
--müşterilerin isimlerini ve yaşlarını listeleyin.
Select CustomersName, Age 
From Customers
WHERE age BETWEEN 20 AND 40 AND City='Ankara';

--Soru 9:
--Customers tablosunda, şehir ve yaşa göre
--gruplandırarak her grup için ortalama yaşı hesaplayan bir sorgu yazın.
SELECT City, Age, AVG(Age) AS AverageAge
FROM Customers
GROUP BY City, Age;

--Soru 10:
--Customers tablosunda, her şehirdeki en genç müşterinin
--yaşını ve adını listeleyen bir sorgu yazın.
SELECT City, CustomerName, MIN(Age) AS YoungestAge
FROM Customers
GROUP BY City;

--Soru 11:
--Customers tablosuna yeni bir müşteri ekleyin. Adı "Ahmet Yılmaz", e-posta adresi "
--ahmetyilmaz@gmail.com", telefon numarası "5551234567", şehir "İzmir", yaşı 28, katılım tarihi bugünün tarihi olsun.
INSERT INTO Customers (CustomerName, Email, Phone, City, Age, JoinDate)
VALUES ('Ahmet Yılmaz', 'ahmetyilmaz@gmail.com', '5551234567', 'İzmir', 28, CURRENT_DATE);

--Soru 12:
--Customers tablosunda, şehir bilgisi "Ankara" olan tüm müşterilerin şehir 
--bilgisini "İstanbul" olarak güncelleyen bir sorgu yazın.
UPDATE Customers
SET City = 'İstanbul'
WHERE City = 'Ankara';


--Soru 13:
--Customers tablosunda, 30 yaşından küçük tüm müşterileri silen bir sorgu yazın.
DELETE FROM Customers
WHERE Age < 30;



--Soru 14:
--Customers tablosuna yeni bir müşteri ekleyin. Adı "Mehmet Aksoy", e-posta adresi "mehmetaksoy@gmail.com",
--telefon numarası "5559876543", şehir "Bursa", yaşı 35, katılım tarihi 2024-06-15.
INSERT INTO Customers (CustomerName, Email, Phone, City, Age, JoinDate)
VALUES ('Mehmet Aksoy', 'mehmetaksoy@gmail.com', '5559876543', 'Bursa', 35, '2024-06-15');




--Soru 15:
--Customers tablosunda, "İstanbul" şehrindeki müşterilerin telefon numaralarını "5550000000" olarak güncelleyin.
DELETE FROM Customers
WHERE City = 'Bursa';
