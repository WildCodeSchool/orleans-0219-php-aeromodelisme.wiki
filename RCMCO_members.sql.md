CREATE TABLE RCMCO.members (id INT PRIMARY KEY NOT NULL AUTO_INCREMENT, firstname VARCHAR(100) NOT NULL, lastname VARCHAR(100) NOT NULL, fonction VARCHAR(100) NOT NULL, email VARCHAR(100) NOT NULL);

INSERT INTO `members` (`id`,`firstname`,`lastname`,`fonction`,`email`) VALUES (1,'Fauvet','Jeremy','President','jeremy@example.com');

INSERT INTO `members` (`id`,`firstname`,`lastname`,`fonction`,`email`) VALUES (2,'Transon','Patrick','Vice-President','patrick@example.com');

INSERT INTO `members` (`id`,`firstname`,`lastname`,`fonction`,`email`) VALUES (3,'Landreau','Francine','Secretaire','francine@example.com');

INSERT INTO `members` (`id`,`firstname`,`lastname`,`fonction`,`email`) VALUES (4,'Transon','Patrick','Secretaire Adjoint','patrick@example.com');

INSERT INTO `members` (`id`,`firstname`,`lastname`,`fonction`,`email`) VALUES (5,'Landreau','Francine','Tresorerie','francine@example.com');

INSERT INTO `members` (`id`,`firstname`,`lastname`,`fonction`,`email`) VALUES (6,'Landreau','Jean-luc','Tresorerie Adjoint','jean-luc@example.com');