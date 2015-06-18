create table Aerolinea (
Id_Aerolinea integer,
Nombre varchar2(100),
CONSTRAINT PK_Id_Aerolinea primary KEY
(Id_Aerolinea));
-----------------------------------------------
create table Avion (
Id_Avion integer,
Id_Aerolinea integer,
Asiento integer,
CONSTRAINT pk_ID_Avion primary KEY(Id_Avion),
CONSTRAINT fk_ID_Aerolinea FOREIGN KEY
(Id_Aerolinea) references Aerolinea(Id_Aerolinea));
-----------------------------------------------------
CREATE SEQUENCE sec_Aerolinea
start with 1
increment  by 1
nomaxvalue;
---------------------------------------------------
CREATE SEQUENCE sec_Avion
start with 1
increment  by 1
nomaxvalue;
-------------------------
CREATE OR REPLACE PROCEDURE guardar_Aerolinea(
My_Id_Aerolinea out integer,
My_Nombre varchar2)
AS
BEGIN
SELECT sec_Aerolinea.Nextval INTO My_Id_Aerolinea FROM dual;

Insert Into Aerolinea VALUES(My_ID_Aerolinea,My_Nombre);
END;
/
-----------------------------------------------
DECLARE 
ALGO INTEGER;
BEGIN
guardar_Aerolinea(ALGO, 'Mexico');
END;
/
---------------------------------------------------
create or replace procedure guardar_avion(

my_Id_Avion out integer, my_Id_Aerolinea in integer,
my_Asiento in integer) 
as
begin 
select sec_Avion.NEXTVAL INTO my_id_Avion from dual;
insert into avion values (my_id_avion, my_id_aerolinea, my_asiento);
end;
/


