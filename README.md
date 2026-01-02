# sql-databases-project2
IF NOT EXISTS (SELECT * FROM sys.databases WHERE name = 'MagazinOnline')
BEGIN
CREATE DATABASE MagazinOnline
END;
GO

USE MagazinOnline;
GO

IF OBJECT_ID('dbo.CategorieProdus','P') IS NOT NULL DROP PROCEDURE CategorieProdus;
IF OBJECT_ID('dbo.Comenzitotal','P') IS NOT NULL DROP PROCEDURE Comenzitotal;
IF OBJECT_ID('dbo.ProduseScumpe','V') IS NOT NULL DROP VIEW ProduseScumpe;
IF OBJECT_ID('dbo.Comenzi','U') IS NOT NULL DROP TABLE Comenzi;
IF OBJECT_ID('dbo.Produse','U') IS NOT NULL DROP TABLE Produse;
IF OBJECT_ID('dbo.Clienti','U')IS NOT NULL DROP TABLE Clienti; 


CREATE TABLE Clienti(
ID_Client INT PRIMARY KEY,
Nume NVARCHAR (50),
Email NVARCHAR(100),
DataInregistrarii DATETIME DEFAULT GETDATE()
);

CREATE TABLE Produse(
ID_Produs INT PRIMARY KEY,
NumeProdus NVARCHAR (50),
Categorie NVARCHAR(50),
Pret DECIMAL(10,2),
Stoc INT
);

CREATE TABLE Comenzi(
ID_Comanda INT PRIMARY KEY,
ID_Client INT FOREIGN KEY REFERENCES Clienti(ID_Client),
ID_Produs INT FOREIGN KEY REFERENCES Produse(ID_Produs),
Cantitate INT,
DataComenzii DATETIME DEFAULT GETDATE()
);

INSERT INTO Clienti(ID_Client,Nume,Email,DataInregistrarii) VALUES
(1,'Vasile','vasile22@gmail.com','2025-02-12'),
(2,'Maria','mmari00@gmail.com','2024-09-20'),
(3,'Oliver','0l1v3r@gmail.com','2019-12-30');

INSERT INTO Produse(ID_Produs,NumeProdus,Categorie,Pret,Stoc) VALUES
(1,'Telefon','Device',9500,100),
(2,'Casti','Gaming',2999,238),
(3,'TV','Device',15999,35),
(4,'Ceas','Device',7000,85),
(5,'PS 5','Gaming',14000,113);

INSERT INTO Comenzi(ID_Comanda,ID_Client,ID_Produs,Cantitate,DataComenzii) VALUES
(1,1,3,1,'2025-03-26'),
(2,3,2,2,'2020-06-09'),
(3,2,1,1,'2024-12-31'),
(4,3,5,1,'2020-05-28');
GO

CREATE NONCLUSTERED INDEX idx_ProduseCategorie ON Produse(Categorie);
CREATE NONCLUSTERED INDEX idx_ClientiNume ON Clienti(Nume);
GO

CREATE VIEW ProduseScumpe
AS
SELECT * FROM Produse
WHERE Pret>5000;
GO

SELECT * FROM ProduseScumpe;
GO

CREATE PROCEDURE Comenzitotal
@ID_client INT,
@Numar INT OUTPUT
AS
SELECT @Numar = COUNT(ID_Comanda) FROM Comenzi
WHERE ID_Client = @ID_client;
GO

DECLARE @Rezultat INT;
EXEC Comenzitotal 3, @Rezultat OUTPUT
SELECT @Rezultat AS ComenziTotal;
GO

SELECT Clienti.Nume, Comenzi.ID_Produs
FROM Clienti
FULL JOIN Comenzi ON Clienti.ID_Client = Comenzi.ID_Client;
GO

CREATE PROCEDURE CategorieProdus
@Categorie NVARCHAR(50),
@Numar INT OUTPUT
AS
SELECT @Numar = COUNT(ID_Produs) FROM Produse
WHERE Categorie = @Categorie;
GO

DECLARE @rezultat INT;
EXEC CategorieProdus 'Gaming', @rezultat OUTPUT
SELECT @rezultat AS ProduseGaming;
GO

--CREATE ROLE EditorProduse
--GRANT SELECT, UPDATE ON Produse TO EditorProduse;
--GO

--CREATE LOGIN User1Vanzari WITH PASSWORD = '9967sell';
--CREATE USER User1Vanzari FOR LOGIN User1Vanzari;
--GO

--EXEC sp_addrolemember 'EditorProduse','User1Vanzari';
--GO

--BACKUP DATABASE MagazinOnline 
--TO DISK = 'C:\html.bak'
--WITH DIFFERENTIAL;
