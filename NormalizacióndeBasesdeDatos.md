# Normalización de Base de Datos — Caso “Gestión de Cursos”

---

## 🎯 Propósito

Transformar la tabla inicial `Registro_Cursos` aplicando las tres primeras formas normales (1NF, 2NF y 3NF) hasta obtener un modelo de base de datos normalizado, libre de redundancias y anomalías.

---

## 🧩 Tabla original (sin normalizar)

Versión inicial con datos compuestos y repetitivos:

| id_registro | curso            | profesor     | correo_profesor                         | alumnos            | correos_alumnos                                                                                                   | creditos | facultad   |
| ----------- | ---------------- | ------------ | --------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------- | -------- | ---------- |
| 1           | Bases de Datos   | Ana Torres   | [ana@uni.edu](mailto:ana@uni.edu)       | Luis, María, Jorge | [luis@uni.edu](mailto:luis@uni.edu), [maria@uni.edu](mailto:maria@uni.edu), [jorge@uni.edu](mailto:jorge@uni.edu) | 4        | Ingeniería |
| 2           | Programación Web | Carlos López | [carlos@uni.edu](mailto:carlos@uni.edu) | Pedro, Ana, Lucía  | [pedro@uni.edu](mailto:pedro@uni.edu), [ana@uni.edu](mailto:ana@uni.edu), [lucia@uni.edu](mailto:lucia@uni.edu)   | 5        | Ingeniería |

**Problemas principales**

* **Violación de atomicidad**: existen listas separadas por comas dentro de celdas.
* **Redundancia**: los créditos y la facultad dependen del curso; el correo del profesor depende del nombre.
* **Anomalías**:

  * *Inserción:* no se puede registrar un nuevo curso sin estudiantes.
  * *Actualización:* cambiar el correo de un profesor implica modificar varias filas.
  * *Eliminación:* borrar una matrícula podría eliminar información del curso.

---

## 1️⃣ Primera Forma Normal (1NF)

**Regla:** todos los atributos deben contener valores únicos y atómicos.

**Acción aplicada:** dividir las listas de alumnos y correos en registros separados o en una tabla independiente.

**Resultado intermedio:**

* `Oferta_1NF(id_registro, curso, profesor, correo_profesor, creditos, facultad)`
* `Inscripcion_1NF(id_registro, alumno, correo_alumno, PK(id_registro, correo_alumno))`

---

## 2️⃣ Segunda Forma Normal (2NF)

**Regla:** eliminar dependencias parciales, es decir, que un atributo dependa solo de parte de una clave compuesta.

**Medidas tomadas:**

* Crear tablas independientes para `Curso`, `Profesor`, `Alumno` y `Facultad`.
* Los cursos dictados por profesores se representan en `OfertaCurso`.
* La relación entre estudiantes y ofertas queda en `Inscripcion`.

---

## 3️⃣ Tercera Forma Normal (3NF)

**Regla:** eliminar dependencias transitivas entre atributos no clave.

**Ajustes realizados:**

* Los campos `creditos` y `facultad` pasan a la tabla `Curso`.
* El correo del profesor se almacena en `Profesor`.
* Las relaciones de oferta y matrícula se mantienen mediante claves foráneas.

---

## 🧱 Esquema final (en 3NF)

```sql
CREATE TABLE Facultad (
  id_facultad SERIAL PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Curso (
  id_curso SERIAL PRIMARY KEY,
  nombre VARCHAR(120) NOT NULL UNIQUE,
  creditos SMALLINT NOT NULL CHECK (creditos BETWEEN 1 AND 20),
  id_facultad INT NOT NULL REFERENCES Facultad(id_facultad)
);

CREATE TABLE Profesor (
  id_profesor SERIAL PRIMARY KEY,
  nombre VARCHAR(120) NOT NULL,
  correo VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE Alumno (
  id_alumno SERIAL PRIMARY KEY,
  nombre VARCHAR(120) NOT NULL,
  correo VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE OfertaCurso (
  id_oferta SERIAL PRIMARY KEY,
  id_curso INT NOT NULL REFERENCES Curso(id_curso),
  id_profesor INT NOT NULL REFERENCES Profesor(id_profesor),
  UNIQUE (id_curso, id_profesor)
);

CREATE TABLE Inscripcion (
  id_oferta INT NOT NULL REFERENCES OfertaCurso(id_oferta) ON DELETE CASCADE,
  id_alumno INT NOT NULL REFERENCES Alumno(id_alumno) ON DELETE CASCADE,
  PRIMARY KEY (id_oferta, id_alumno)
);
```

---

## 👁️‍🗨️ Vistas de consulta

```sql
CREATE OR REPLACE VIEW vista_ofertas AS
SELECT o.id_oferta, c.nombre AS curso, c.creditos, f.nombre AS facultad,
       p.nombre AS profesor, p.correo AS correo_profesor
FROM OfertaCurso o
JOIN Curso c ON c.id_curso = o.id_curso
JOIN Profesor p ON p.id_profesor = o.id_profesor
JOIN Facultad f ON f.id_facultad = c.id_facultad;

CREATE OR REPLACE VIEW vista_inscripciones AS
SELECT o.id_oferta, c.nombre AS curso, a.nombre AS alumno, a.correo
FROM Inscripcion i
JOIN OfertaCurso o ON o.id_oferta = i.id_oferta
JOIN Curso c ON c.id_curso = o.id_curso
JOIN Alumno a ON a.id_alumno = i.id_alumno;
```

---

## ⚙️ Índices recomendados

```sql
CREATE INDEX idx_oferta_curso     ON OfertaCurso (id_curso);
CREATE INDEX idx_oferta_profesor  ON OfertaCurso (id_profesor);
CREATE INDEX idx_inscripcion_of   ON Inscripcion (id_oferta);
CREATE INDEX idx_inscripcion_alum ON Inscripcion (id_alumno);
```

---

## 📚 Carga de datos de ejemplo

```sql
INSERT INTO Facultad (nombre) VALUES ('Ingeniería');

INSERT INTO Curso (nombre, creditos, id_facultad)
VALUES ('Bases de Datos', 4, 1),
       ('Programación Web', 5, 1);

INSERT INTO Profesor (nombre, correo)
VALUES ('Ana Torres', 'ana@uni.edu'),
       ('Carlos López', 'carlos@uni.edu');

INSERT INTO OfertaCurso (id_curso, id_profesor) VALUES (1,1), (2,2);

INSERT INTO Alumno (nombre, correo) VALUES
('Luis','luis@uni.edu'), ('María','maria@uni.edu'), ('Jorge','jorge@uni.edu'),
('Pedro','pedro@uni.edu'), ('Ana','ana_est@uni.edu'), ('Lucía','lucia@uni.edu');

INSERT INTO Inscripcion (id_oferta, id_alumno)
SELECT 1, id_alumno FROM Alumno WHERE correo IN ('luis@uni.edu','maria@uni.edu','jorge@uni.edu');

INSERT INTO Inscripcion (id_oferta, id_alumno)
SELECT 2, id_alumno FROM Alumno WHERE correo IN ('pedro@uni.edu','ana_est@uni.edu','lucia@uni.edu');
```

---

## 🔍 Consultas de validación

```sql
SELECT * FROM vista_ofertas ORDER BY id_oferta;
SELECT * FROM vista_inscripciones ORDER BY id_oferta, alumno;

SELECT o.id_oferta, c.nombre AS curso, COUNT(*) AS total_inscritos
FROM Inscripcion i
JOIN OfertaCurso o ON o.id_oferta = i.id_oferta
JOIN Curso c ON c.id_curso = o.id_curso
GROUP BY o.id_oferta, c.nombre
ORDER BY o.id_oferta;
```

---

## 🧭 Conclusión

El proceso de normalización permitió transformar una tabla con datos redundantes y no atómicos en un conjunto coherente de tablas en **Tercera Forma Normal (3NF)**.
El nuevo diseño garantiza consistencia, evita duplicaciones y elimina las anomalías de inserción, modificación y eliminación. Además, facilita la consulta mediante vistas y mejora el rendimiento con índices estratégicos.

---
