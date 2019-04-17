Nom de la base de données : RCMCO

***

Table évènement:
CREATE TABLE `RCMCO`.`events` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(100) NOT NULL,
  `description` TEXT NOT NULL,
  `event_date` DATE NOT NULL,
  `picture` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`));
