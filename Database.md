[Plan of the website](https://github.com/cxfcdcpu/CSSA_ROLLA_WEB/wiki/Plan)

***
We don't consider cascade because I want every products be a record. If products modified, it be another products and have another produces ID. So we don't need cascade. 

table and relations:

user table: store the users information   
CREATE TABLE `USER`(
`userID` INT UNSIGNED NOT NULL AUTO_INCREMENT,  
`userName` VARCHAR(20) NOT NULL,  
`userType` ENUM('admin','partnar','member') NOT NULL,  
`email` VARCHAR(30) NOT NULL,  
`road` VARCHAR(50),     
`city` VARCHAR(30),   
`state` VARCHAR(4),  
`ZIP` INT,   
`phone` INT,   
`pass` VARCHAR(20) NOT NULL,  
`firstName` VARCHAR(20) NOT NULL,  
`lastName` VARCHAR(40) NOT NULL,  
`credit` INT NOT NULL DEFAULT 0,  
`date_expire` DATE NOT NULL,  
`date_create` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,  
`date_modified` TIMESTAMP NOT NULL DEFAULT '0000-00-00 00:00:00',   
PRIMARY KEY(`userID`),  
UNIQUE KEY `username`(`username`),  
UNIQUE KEY `email`(`email`),  
) DEFAULT CHARSET=utf8;  

order table: store every transaction the seller, the buyer and the item.  
//order never disappear after ordered, order can be cancelled or finished.
orderID INT UNSIGNED NOT NULL AUTO_INCREMENT  
sellerID INT UNSIGNED NOT NULL  
buyerID INT UNSIGNED NOT NULL  
productID INT UNSIGNED NOT NULL  
status VARCHAR(20) NOT NULL  
payMethod ENUM{CHECK, BILLPAY, CASH, FREE, EXCHANGE, DEPOSIT, TRANSFER} NOT NULL  
location VARCHAR(100) NOT NULL  
price DECIMAL(6,2) UNSIGNED NOT NULL    
startDate  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP  
pickDate TIMESTAMP  DEFAULT CURRENT_TIMESTAMP  
expireDate TIMESTAMP NOT NULL  
comment VARCHAR(255)   
PRIMARY KEY ('orderID'),  
KEY 'buyerID'  

product table: store the products information and stock information  
//products never disappear after listed, products number will be 0 after it been bought  

productID INT UNSIGNED NOT NULL AUTO_INCREMENT 
img VARCHAR(77) NOT NULL



