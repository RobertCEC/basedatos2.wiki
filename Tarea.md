CREATE TABLE USUARIO1(
ID_USUARIO1 INTEGER,
NOMBRE VARCHAR2(120),
EMAIL VARCHAR2(90),
SUELDO_BASE FLOAT,
CONSTRAINT PK_ID_USUARIO1 primary key(ID_USUARIO1));
------------------------------------------------------------------
CREATE sequence SEC_USUARIO1
start with 1
increment by 1
nomaxvalue;
------------------------------------------------------------------
create OR replace procedure GUARDAR_USUARIO1(
my_id_usuario1 OUT integer,
my_nombre IN varchar2,
my_email in varchar2,
my_sueldo_base IN float)
as
begin
select SEC_USUARIO1.NEXTVAL INTO my_id_usuario1 FROM DUAL;
insert INTO USUARIO1 values(my_id_usuario1,my_nombre,my_email,my_sueldo_base);
end;
/
----------------------------------------------------------------------
DECLARE
ALGO integer;
BEGIN
GUARDAR_USUARIO1(ALGO,'ROBERTO','ALGO.COM',35000);
END;
/
------------------------
SELECT * FROM USUARIO1;
