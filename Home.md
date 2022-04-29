# Descripción

Proyecto de test para aplicación ASP.NET Core Web App MVC en .NET 5 con Enity Framework 5.0.

El proyecto necesita de una conexión a una BD SQL Express "Model". Esta BD necesita la tabla "Products".
Se adjunta al proyecto una copia de la BD.
Cadena de conexión para la BD: "Server=localhost\SQLEXPRESS;Database=model;Trusted_Connection=True;"
No se usa autentificación ya que no es necesaria para este test.

Script para la tabla "Products", por si no se quiere restaurar la copia de BD:

```SQL
	CREATE TABLE [dbo].[Products](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[name] [varchar](255) NOT NULL,
	[description] [varchar](max) NULL,
	[price] [decimal](18, 2) NOT NULL,
	[FamilyProduct] [varchar](255) NULL,
	PRIMARY KEY CLUSTERED 
	(
		[id] ASC
	)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
	) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
	GO
```

Este proyecto contiene Swagger y UnitTest.

# Capturas:
## Listar productos:
<img width="961" alt="image" src="https://user-images.githubusercontent.com/73065300/165928995-944e7b38-54c8-4f17-9b2f-3d44770d8c0e.png">

## Agregar producto:
<img width="961" alt="image" src="https://user-images.githubusercontent.com/73065300/165929175-a5c07129-fe97-4ddc-96ce-f07818c0bc1a.png">

## Swagger:
<img width="961" alt="image" src="https://user-images.githubusercontent.com/73065300/165929283-8ccb52a3-5b1b-4bf9-94e7-c78bdf53cc6d.png">

