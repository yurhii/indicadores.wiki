Sistema de Consulta de Indicadores del proyecto SIAR.
Este sistema, esta hecho con base de datos postgres 9.1 y con framework codeignite.
Para que nos muestre la  consulta con tablas cruzadas se usa la funcion tablefunc.
En windows.
la funcion esta dentro de C:\Program Files (x86)\PostgreSQL\9.1\share\extension
ahi encontramos el archivo tablefunc--1.0.sql
para ejecutar este archivo abrimos en pgadmin una ventana de consulta y solo basta con ejecutar el sigueinte comando
create extension tablefunc;
con esto ya tendremos activdado la funcion crosstab


