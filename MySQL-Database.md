If you choose to install the database to allow users to save their work, the below queries will create the database and tables in MySQL.

```mysql

CREATE DATABASE `writtenkittendb` /*!40100 DEFAULT CHARACTER SET latin1 */;
CREATE TABLE `savedwork` ( 
  `saveid` int(11) NOT NULL AUTO_INCREMENT, 
  `userid` int(11) NOT NULL, 
  `tabid` int(11) NOT NULL DEFAULT 1, 
  `work` LONGTEXT NOT NULL DEFAULT '', 
  PRIMARY KEY (`saveid`), 
  KEY `savedworkkeys` (`userid`,`tabid`) 
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=latin1;

CREATE TABLE `user` ( 
  `userid` int(11) NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(50) NOT NULL,
  `password` VARCHAR(255) NOT NULL DEFAULT '',
  `email` VARCHAR (255) NOT NULL DEFAULT '',
  PRIMARY KEY (`userid`),
  KEY `userkeys` (`email`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=latin1;

CREATE TABLE `tabs` ( 
  `tabid` int(11) NOT NULL AUTO_INCREMENT,
  `userid` int(11) NOT NULL,
  `title` VARCHAR(255) NOT NULL DEFAULT '',
  PRIMARY KEY (`tabid`),
  KEY `tabkeys` (`userid`) 
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=latin1;
```