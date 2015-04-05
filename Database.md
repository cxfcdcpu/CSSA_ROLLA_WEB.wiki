[Plan of the website](https://github.com/cxfcdcpu/CSSA_ROLLA_WEB/wiki/Plan)

***
We don't consider cascade because I want every products be a record. If products modified, it be another products and have another produces ID. So we don't need cascade. 

table and relations:

user table: store the users information   
userID INT UNSIGNED NOT NULL AUTO_INCREMENT  
userName VARCHAR(20) NOT NULL  
userType ENUM{"admin","partnar","member"} NOT NULL  
email VARCHAR(30) NOT NULL  
pass VARCHAR(20) NOT NULL  
firstName VARCHAR(20) NOT NULL  
lastName VARCHAR(40) NOT NULL  
date_expire DATE NOT NULL  
date_create TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP  
date_modified TIMESTAMP NOT NULL DEFAULT '0000-00-00 00:00:00';  
PRIMARY KEY('userID')  
UNIQUE KEY 'username'  
UNIQUE KEY 'email'  
  
order table: store every transaction the seller, the buyer and the item.




