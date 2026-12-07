<p align="center"><img src="assets/banner.webp" alt="Connecting MySQL to Python" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/-Learning%20project%202023-0b1120?style=flat-square" alt="Learning project 2023"> <img src="https://img.shields.io/badge/license-GPL--3.0-22d3ee?style=flat-square&labelColor=0b1120" alt="License"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

# Connecting MySQL to Python

> **Learning project (2023, UpgradeHub Madrid).** Kept as a record of how I learned. It is not maintained; see my [current work](https://arielgiamportone.github.io/en/).

A short notebook on connecting to a MySQL database from Python in Visual Studio Code. It opens a connection with mysql-connector, runs queries with a cursor, loads the results into pandas and lists the database tables. The README discusses the role of database administrators.

### What it does

- Connection with mysql.connector, error handling and closing
- Queries with a cursor and fetchall()
- pandas.read_sql into a DataFrame and export to CSV
- Inspection of INFORMATION_SCHEMA.TABLES and SHOW TABLES

### Results

- Connection test printed 'Todo Correcto 5.7.39-42-log'
- Sample fast-food schema with tables such as EMPLEADO, PEDIDO, PRODUCTO, REPARTIDOR

### Data

Course MySQL database (fast-food example, not included)

### Stack

`mysql-connector-python` · `pandas`

### Run it

```bash
pip install mysql-connector-python pandas
jupyter notebook SQL_on_python.ipynb
```

### Notes and limitations

Needs access to a MySQL server; credentials in the notebook are placeholders. pandas warns that read_sql expects an SQLAlchemy connection.

## Español

# Conexión de MySQL con Python

> **Proyecto de aprendizaje (2023, UpgradeHub Madrid).** Lo conservo como registro de cómo aprendí. No se mantiene; mi [trabajo actual](https://arielgiamportone.github.io/) está en el portfolio.

Cuaderno breve sobre cómo conectarse a una base de datos MySQL desde Python en Visual Studio Code. Abre una conexión con mysql-connector, lanza consultas con un cursor, carga los resultados en pandas y lista las tablas de la base de datos. El README comenta el papel de los administradores de bases de datos.

### Qué hace

- Conexión con mysql.connector, gestión de errores y cierre
- Consultas con cursor y fetchall()
- pandas.read_sql a un DataFrame y exportación a CSV
- Consulta de INFORMATION_SCHEMA.TABLES y SHOW TABLES

### Resultados

- La prueba de conexión imprimió «Todo Correcto 5.7.39-42-log»
- Esquema de ejemplo de comida rápida con tablas como EMPLEADO, PEDIDO, PRODUCTO, REPARTIDOR

### Datos

Base de datos MySQL del curso (ejemplo de comida rápida, no incluida)

### Tecnologías

`mysql-connector-python` · `pandas`

### Cómo ejecutarlo

```bash
pip install mysql-connector-python pandas
jupyter notebook SQL_on_python.ipynb
```

### Notas y limitaciones

Necesita acceso a un servidor MySQL; las credenciales del cuaderno son marcadores. pandas avisa de que read_sql espera una conexión de SQLAlchemy.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · GPL-3.0</sub></p>
