Trabajo Práctico Intermedio

Evaluación de Bases de Datos: Diseño de Esquema

Curso: Backend Developer
Proyecto: Fletes Benevento
Alumno: Emanuel Benevento
Tecnología de base de datos: MongoDB

1. Elección del dominio

Descripción del proyecto

Fletes Benevento es una aplicación web destinada a gestionar solicitudes de servicios de fletes y traslados de mercadería, permitiendo que los clientes registren sus pedidos, indiquen los domicilios de origen y destino, seleccionen el tipo de servicio y consulten el estado de sus solicitudes.

El sistema será utilizado por clientes y administradores. Los clientes podrán realizar solicitudes de fletes, mientras que los administradores podrán gestionar los pedidos y actualizar su estado.

Entidades principales

El modelo de datos estará compuesto por tres colecciones obligatorias:

Usuarios: almacena los datos de los clientes y administradores.

Solicitudes: representa los pedidos de fletes realizados por los clientes. Es la entidad principal del negocio.

Categorías: almacena los diferentes tipos de servicios ofrecidos por Fletes Benevento.

2. Diagrama del modelo

El sistema utilizará MongoDB como base de datos no relacional.

Se implementarán tres colecciones relacionadas mediante referencias ObjectId.

Diagrama de relaciones


```mermaid
erDiagram
    USUARIOS ||--o{ SOLICITUDES : realiza
    CATEGORIAS ||--o{ SOLICITUDES : clasifica

    USUARIOS {
        ObjectId _id
        String nombre
        String apellido
        String email
        String telefono
        String rol
        Boolean activo
        Date createdAt
    }

    CATEGORIAS {
        ObjectId _id
        String nombre
        String descripcion
        Boolean activa
    }

    SOLICITUDES {
        ObjectId _id
        ObjectId usuarioId
        ObjectId categoriaId
        Object origen
        Object destino
        String descripcion
        Number pesoKg
        Date fechaSolicitada
        String estado
        Number precioEstimado
        Date createdAt
    }
```

Descripción de las colecciones y sus atributos

Colección: usuarios

Campo

Tipo de dato

Descripción

_id

ObjectId

Identificador único

nombre

String

Nombre del usuario

apellido

String

Apellido del usuario

email

String

Correo electrónico

telefono

String

Número de contacto

rol

String

Cliente o administrador

activo

Boolean

Indica si la cuenta está activa

createdAt

Date

Fecha de creación

Colección: categorias

Campo

Tipo de dato

Descripción

_id

ObjectId

Identificador único

nombre

String

Nombre del servicio

descripcion

String

Descripción del servicio

activa

Boolean

Indica si está disponible

Colección: solicitudes

Campo

Tipo de dato

Descripción

_id

ObjectId

Identificador único

usuarioId

ObjectId

Referencia a usuarios

categoriaId

ObjectId

Referencia a categorias

origen

Object

Domicilio de origen

destino

Object

Domicilio de destino

descripcion

String

Descripción de la carga

pesoKg

Number

Peso aproximado en kilogramos

fechaSolicitada

Date

Fecha solicitada para el traslado

estado

String

Estado actual de la solicitud

precioEstimado

Number

Precio estimado del servicio

createdAt

Date

Fecha de creación de la solicitud

Los objetos origen y destino tendrán los siguientes atributos:

Campo

Tipo de dato

calle

String

localidad

String

provincia

String

codigoPostal

String

3. Justificación de embeber vs. referenciar

Para el diseño de la base de datos de Fletes Benevento se decidió utilizar referencias y documentos embebidos, dependiendo de la función que cumple cada información dentro del sistema.

¿Por qué se utilizan referencias?

Usuarios y solicitudes

Se utiliza una referencia mediante usuarioId para relacionar cada solicitud con el usuario que la realizó.

Un mismo cliente puede realizar múltiples solicitudes de fletes. Por eso, resulta conveniente mantener los usuarios en una colección independiente.

Esto permite evitar la duplicación de información personal y facilita la actualización de los datos de cada cliente.

Categorías y solicitudes

Se utiliza una referencia mediante categoriaId para relacionar cada solicitud con el tipo de servicio correspondiente.

Una categoría puede estar asociada a muchas solicitudes. Mantener las categorías en una colección independiente permite reutilizarlas en diferentes pedidos y modificarlas sin tener que actualizar cada solicitud individualmente.

¿Por qué se utilizan documentos embebidos?

Dentro de la colección solicitudes se decidió embeber los domicilios de origen y destino.

Esto se debe a que cada solicitud tiene sus propios domicilios, que no necesitan existir como entidades independientes ni ser reutilizados en otras partes del sistema.

Además, ambos domicilios se consultarán habitualmente junto con la información de la solicitud.

Por este motivo, utilizar objetos embebidos permite mantener toda la información necesaria del traslado dentro de un mismo documento.

Conclusión

Se eligió un modelo mixto:

Referencias para relacionar usuarios y categorías con las solicitudes.

Documentos embebidos para almacenar los domicilios de origen y destino.

Esta estructura permite evitar duplicaciones innecesarias y mantener una organización clara de los datos.

4. Índices propuestos

Se proponen los siguientes índices para mejorar las consultas y mantener la integridad de los datos.

Colección

Índice

Tipo

Utilidad

usuarios

email

Único

Evita que dos usuarios tengan el mismo correo electrónico.

usuarios

rol

Simple

Facilita la búsqueda de usuarios según su función.

solicitudes

usuarioId

Simple

Permite encontrar rápidamente las solicitudes de un cliente.

solicitudes

categoriaId

Simple

Permite filtrar solicitudes por tipo de servicio.

solicitudes

estado

Simple

Facilita la búsqueda de solicitudes según su estado.

solicitudes

fechaSolicitada

Simple

Permite ordenar y buscar solicitudes por fecha.

Estos índices ayudarán a mejorar el rendimiento de las consultas a medida que aumente la cantidad de usuarios y solicitudes.


# 5. Documentos de ejemplo

A continuación se presentan ejemplos de documentos JSON para cada una de las tres colecciones.


Los identificadores utilizados son ficticios y se mantienen coherentes entre las diferentes colecciones para representar correctamente las relaciones.

En los ejemplos JSON, los campos _id, usuarioId y categoriaId se representan mediante cadenas de texto de 24 caracteres hexadecimales. Al implementar los modelos con Mongoose, estos campos se definirán como ObjectId. De esta manera, se mantiene la coherencia entre los ejemplos JSON y el modelo de datos propuesto.


## 5.1 Colección: usuarios

```json
[
  {
    "_id": "650000000000000000000001",
    "nombre": "Juan",
    "apellido": "Perez",
    "email": "juanperez@email.com",
    "telefono": "1123456789",
    "rol": "cliente",
    "activo": true,
    "createdAt": "2026-12-01T10:00:00.000Z"
  },
  {
    "_id": "650000000000000000000002",
    "nombre": "Martin",
    "apellido": "Gomez",
    "email": "martingomez@email.com",
    "telefono": "1145678901",
    "rol": "cliente",
    "activo": true,
    "createdAt": "2026-12-02T11:30:00.000Z"
  },
  {
    "_id": "650000000000000000000003",
    "nombre": "Administrador",
    "apellido": "Benevento",
    "email": "admin@fletesbenevento.com",
    "telefono": "1167875523",
    "rol": "admin",
    "activo": true,
    "createdAt": "2026-12-01T09:00:00.000Z"
  }
]
```

## 5.2 Colección: categorias

```json
[
  {
    "_id": "660000000000000000000001",
    "nombre": "Fletes y mudanzas",
    "descripcion": "Traslado de muebles, electrodomesticos y objetos personales.",
    "activa": true
  },
  {
    "_id": "660000000000000000000002",
    "nombre": "Paqueteria",
    "descripcion": "Traslado y entrega de paquetes y mercaderia.",
    "activa": true
  },
  {
    "_id": "660000000000000000000003",
    "nombre": "Transporte de mercaderia",
    "descripcion": "Traslado de materiales, herramientas y diferentes tipos de carga.",
    "activa": true
  }
]
```

## 5.3 Colección: solicitudes

```json
[
  {
    "_id": "670000000000000000000001",
    "usuarioId": "650000000000000000000001",
    "categoriaId": "660000000000000000000001",
    "origen": {
      "calle": "Avellaneda",
      "localidad": "Avellaneda",
      "provincia": "Buenos Aires",
      "codigoPostal": "1870"
    },
    "destino": {
      "calle": "Avenida San Martin",
      "localidad": "Quilmes",
      "provincia": "Buenos Aires",
      "codigoPostal": "1878"
    },
    "descripcion": "Traslado de muebles y cajas.",
    "pesoKg": 300,
    "fechaSolicitada": "2026-12-15T09:00:00.000Z",
    "estado": "pendiente",
    "precioEstimado": 45000,
    "createdAt": "2026-12-08T10:00:00.000Z"
  },
  {
    "_id": "670000000000000000000002",
    "usuarioId": "650000000000000000000002",
    "categoriaId": "660000000000000000000002",
    "origen": {
      "calle": "Mitre 1200",
      "localidad": "Lanus",
      "provincia": "Buenos Aires",
      "codigoPostal": "1824"
    },
    "destino": {
      "calle": "Rivadavia 500",
      "localidad": "Banfield",
      "provincia": "Buenos Aires",
      "codigoPostal": "1828"
    },
    "descripcion": "Entrega de paquetes.",
    "pesoKg": 50,
    "fechaSolicitada": "2026-12-16T14:00:00.000Z",
    "estado": "confirmada",
    "precioEstimado": 18000,
    "createdAt": "2026-12-08T10:30:00.000Z"
  },
  {
    "_id": "670000000000000000000003",
    "usuarioId": "650000000000000000000001",
    "categoriaId": "660000000000000000000003",
    "origen": {
      "calle": "Camino General Belgrano",
      "localidad": "Avellaneda",
      "provincia": "Buenos Aires",
      "codigoPostal": "1870"
    },
    "destino": {
      "calle": "Ruta 25",
      "localidad": "Belen de Escobar",
      "provincia": "Buenos Aires",
      "codigoPostal": "1625"
    },
    "descripcion": "Traslado de materiales y herramientas.",
    "pesoKg": 250,
    "fechaSolicitada": "2026-12-18T08:00:00.000Z",
    "estado": "finalizada",
    "precioEstimado": 65000,
    "createdAt": "2026-12-08T11:00:00.000Z"
  }
]
```

Conclusión general

El diseño de la base de datos de Fletes Benevento permite organizar la información necesaria para gestionar los servicios de fletes y traslados.

Se definieron tres colecciones principales: usuarios, solicitudes y categorías. Se establecieron relaciones mediante referencias ObjectId y se utilizaron documentos embebidos para almacenar los domicilios de origen y destino.

También se propusieron índices para optimizar las búsquedas y se incorporaron documentos JSON de ejemplo que respetan la estructura y las relaciones planteadas.

Este modelo servirá como base para desarrollar posteriormente la API utilizando Node.js, Express y MongoDB con Mongoose durante los próximos módulos de la cursada.