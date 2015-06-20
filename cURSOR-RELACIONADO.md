CREATE TABLE AEROLINEA (ID_AEROLINEA INTEGER,
 NOMBRE VARCHAR2(120),
CONSTRAINT ID_AEROLINEA_PK PRIMARY KEY(ID_AEROLINEA));

CREATE TABLE AVION (ID_AVION INTEGER,
  ID_AEROLINEA INTEGER, ASIENTO INTEGER,
CONSTRAINT ID_AVION_PK PRIMARY KEY(ID_AVION),
CONSTRAINT ID_AEROLINEA_FK FOREIGN KEY(ID_AEROLINEA)
REFERENCES AEROLINEA(ID_AEROLINEA));

create sequence SEC_AEROLINEA
start with 1
increment by 1
nomaxvalue;

create sequence SEC_AVION
start with 1
increment by 1
nomaxvalue;

create or replace PROCEDURE GUARDAR_AEROLINEA(
MY_ID_AEROLINEA OUT INTEGER, MY_NOMBRE IN VARCHAR2)
AS
BEGIN 
SELECT SEC_AEROLINEA.NEXTVAL INTO MY_ID_AEROLINEA FROM DUAL;
INSERT INTO AEROLINEA VALUES(MY_ID_AEROLINEA, MY_NOMBRE);
END;
/



create or replace PROCEDURE GUARDAR_AVION(
MY_ID_AVION OUT INTEGER,MY_ID_AEROLINEA IN INTEGER,
  MY_ASIENTOS IN INTEGER)
AS
BEGIN 
SELECT SEC_AVION.NEXTVAL INTO MY_ID_AVION FROM DUAL;
INSERT INTO AVION VALUES(MY_ID_AVION, MY_ID_AEROLINEA,
MY_ASIENTOS);
END;
/

SELECT * FROM aerolinea;

DECLARE ALGITO INTEGER; 
BEGIN Guardar_Avion(ALGITO, Aeromexico);
BEGIN Guardar_Avion(ALGITO, Continental);
BEGIN Guardar_Avion(ALGITO, Airbus);
BEGIN Guardar_Avion(ALGITO, American Air);
END;
/

DECLARE valor INTEGER; 
BEGIN Guardar_Avion(valor, 1, 200 );
BEGIN Guardar_Avion(valor, 2, 120 );
BEGIN Guardar_Avion(valor, 1, 140 );
BEGIN Guardar_Avion(valor, 1, 160 );
END;
/

SELECT * FROM  avion;
SET serveroutput ON;

DECLARE 
CURSOR cursor_aeropuerto is SELECT aero.nombre , avi.asiento
FROM aerolinea aero , avion avi 
WHERE aero.id_aerolinea = avi.id_aerolinea;

BEGIN 
FOR rec_gistro IN cursor_aeropuerto LOOP
dbms_output.put_line('Aerolinea: '|| rec_gistro.nombre || '   El numero de asientos es:' || rec_gistro.asiento);
END LOOP;
END;
/
