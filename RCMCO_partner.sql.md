CREATE TABLE `RCMCO`.`partner` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `image` VARCHAR(255) NOT NULL,
  `url` VARCHAR(255) NOT NULL,

  PRIMARY KEY (`id`));

INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo saint jean de la ruelle', 'st_jean_ruelle.jpg');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo centre val de loire', 'centre-val-de-loire.png');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo loiret', 'CGloiret.jpg');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo FFAM', 'logo-FFAM.jpg');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo cnds', 'logo_cnds.jpg');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo aderanet', 'Aderanet.gif');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo guns and wilder', 'logo_gunsAndwilder.jpg');
INSERT INTO `RCMCO`.`partner` (`name`, `image`) VALUES ('logo wild code school', 'logoWildCodeSchool.png');

