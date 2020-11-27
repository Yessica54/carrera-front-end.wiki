## Breve historia de las bases de datos

Las bases de datos se guardan en plano anteriormente, luego se crean las base de datos relacionales 

## Puntos Fuertes de las RBD

* Multipropósito
* Ampliamente utilizadas
* Información consistente
* Flexible
* Retrocompatible
* Completamente programable

## ¿Qué es la ciencia de datos?

Un científico de datos entiende el negocio y sus necesidades para traducirlo a los demás equipos de datos. El científico de datos es el líder.Su trabajo da impacto a la organización
* DBAs
* Analistas
* Ingenieros
En muchas organizaciones va a haber una única persona que se encargue de todo el proceso de datos
* Contar historias con los datos
* Las habilidades siempre van a ser necesarias en cualquier organización

## Aplicación de la ciencia de datos

* **Data Driven**. Toma de decisiones basadas en datos e informada
* **Información significativa**. Entender de que manera podemos aprovechar siertos datos para decir que cosa y cómo la vamos a presentar
* ** Mostrar y presentar los datos** en el formato y estructura adecuada. Tabla, tendencias, Dashboards
* **Discriminación de datos** para realizar modelos de ML
* **Contar una historia** con los datos

## Equipos orientados a datos

* **DBA **(Dabta Base Administrator) Mantener y administrar el motor de base de datos
* **Data Warehouse** (Almacén de datos). Guardar datos pensando a futuro para poder trabajarse
* **ETL/ Data Pipelines** Llevar datos de un lado a otro
* **BI (Business Intelligence)** Precursores del DataScience, empezar a extraer datos y entender los datos y sus repercusiones, encontrar patrones
* **Data Science** Entender a la organización e impactarla de forma positiva
* **ML (Machine Learning)** Técnica para clasificar información o realizar predicciones con datos historicos

## Data science vs. Machine Learning

**ML **es un conjunto de ciencias, estrategias, disciplinas y algoritmos que nos van ayudar a tomar la capacidad de computo de las maquinas para resolver problemas de clasificación, de forma que se haga de forma automática, otro punto es realizar predicciones con base a patrones para generar tendencias acorde al comportamiento historico para predecir el futuro

**Data Science **Conoce a la organización y empresa a detalle para poder hacer algo al respecto. Toma todas las variables de la organización y herramientas disponibles para causar el mejor impacto

## PLPGSQL: Stored procedures

Para crearla un procedures de sql

``` sql
CREATE OR REPLACE PROCEDURE test_drpcreate_procedure()
LANGUAGE SQL
AS $$
	DROP TABLE IF EXISTS aaa;
	CREATE TABLE aaa (bbb char(5) CONSTRAINT fristkey PRIMARY KEY);
$$;
```

Para llamar el procedures 

``` sql
CALL test_drpcreate_procedure();
```


Para crear una función de postresql 

``` sql
CREATE OR REPLACE FUNCTION test_dropcreate_function()
RETURNS VOID 
LANGUAGE plpgsql
AS $$
	BEGIN
		DROP TABLE IF EXISTS aaa;
		CREATE TABLE aaa(bbb char(5)CONSTRAINT fristkey PRIMARY KEY, ccc char(5) );
		DROP TABLE IF EXISTS aaab;
		CREATE TABLE aaab(bbb char(5)CONSTRAINT secundkey PRIMARY KEY, ccc char(5) );
	END
$$;

// llamandola

SELECT test_dropcreate_function();
```

## PLPGSQL: conteo, registro y triggers

``` sql
CREATE OR REPLACE FUNCTION duplicate_records()
RETURNS trigger
LANGUAGE plpgsql
AS $$
	BEGIN
		INSERT INTO aaab(bbba, ccca)
		VALUES (NEW.bbb, NEW.ccc);
		RETURN NEW;
	END
$$;

CREATE TRIGGER aaa_changes
	BEFORE INSERT
	ON aaa
	FOR EACH ROW
	EXECUTE PROCEDURE duplicate_records();

```

## PLPGSQL: Aplicado a data science



