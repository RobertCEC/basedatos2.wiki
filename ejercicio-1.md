Ejercico 1:
suponer que: el sueldo por hora es de $200 y las horas laboradas son 48 Hrs.
actualizar el sueldo_base como sigue:

El nuevo sueldo debe ser acomulado del anterior para c/trabajador, si el 
trabajador gana igual o mas de $6000 si el nuevo sueldo por hora es de 200 sera de 300

Respuesta:
-- CURSOR EXPÑICITO CON UPDATE
DECLARE
SUELDO_BASE INTEGER:=200;
CURSOR CUR_PAGAR_NOMINA IS SELECT * FROM USUARIO1 FOR UPDATE;
BEGIN

FOR REC_USUARIO1 IN CUR_PAGAR_NOMINA LOOP
  IF REC_USUARIO1.SUELDO_BASE >=6000 THEN
  UPDATE USUARIO1 SET SUELDO_BASE=REC_USUARIO1.SUELDO_BASE+48*300 WHERE
           CURRENT OF CUR_PAGAR_NOMINA;
     ELSE
   UPDATE USUARIO1 SET SUELDO_BASE=REC_USUARIO1.SUELDO_BASE+48*200 WHERE
           CURRENT OF CUR_PAGAR_NOMINA;
           END IF;
   END LOOP;
   DBMS_OUTPUT.PUT_LINE('PADO DE DOMINA EXITOSO');
   END;
   /
   SELECT * FROM USUARIO1