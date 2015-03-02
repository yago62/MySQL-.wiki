Para importar una base de datos procederemos a abrir un ordenador virtual de Linux, pondremos la formula siguiente:
mysql -u root -p -t < employees.sql durante un rato sigue instalando y luego vuelve a la dieccción\mysql\employees.db>, si usamos la máquina virtual Bitnami daremos a dir; y si es Ubuntu ls.

Para entrar en MySQL:
mysql -u root -p -t intro, luego nos pide el password donde dice:
<type 'help;' or '\h' for help. type'\'toclear the current input statement.mysql>
SHOW DATABASES; esta es para que nos muestre toda la base de datos.

Database
information_schema
employees.
perfomance_schema 
test.

USE employees; esto es para trabajar con la base de datos de los empleados
Database changed.

SHOW TABLES; esto es para ver las tablas de la base de datos con la que se quiere trabajar.
tables_in_employees
-
-
-
-
SHOW FIELDS FROM employees; muestra los campos de cada departamento, cada uno la misma dirección pero cu departamento correspondiente y para mostrar todos los datos de los empleados:
SELECT * FROM employees;

SELECT COUNT(*) FROM table; para ver el número de registros de la base de datos.

SELECT * FROM table LIMIT 10; para buscar hasta el límite de 10 trabajadores.

SELECT * FROM table LIMIT OFFSET 45; a partir del empleado 45 lísta me 10 trabajadores

SELECT * FROM table ORDER BY last_name LIMIT 30; seleccionar empleados por apellidos hasta 30 personas.

SELECT MAX(salary)FROM salaries; para saber el salario máximo de un empleado: SHOW TABLES; buscamos SELECT DISTINCT.

SHOW FIELDS FROM titles; esta es para buscar por cargos.

SELECT DISTINCT(title)FROM titles; y nos lista los cargos.

SELECT DISTINCT (salary) FROM salaries; para ver los distintos salarios.

SELECT DICTINCT (dept_name)FROM departments; para ver los distintos departamentos.

Nombre y fecha de nacimiento de las 50 primeros empleados:
SELECT first_name,birth_date FROM employees LIMIT 50;

Para buscar un empleado por su nombre, ejem: Patricio.
SELECT*FROM employees WHERE first_name='Patricio' ORDER BY last_name,





