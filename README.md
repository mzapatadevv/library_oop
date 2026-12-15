# 📚 Sistema de Biblioteca (POO en Java)

Aplicación de consola que simula una biblioteca para practicar **Programación Orientada a Objetos**: registro de libros, usuarios y control de préstamos y devoluciones.

![Java](https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/Paradigma-POO-blue)

## 🧩 Modelo de clases

| Clase        | Responsabilidad                                         |
| ------------ | ------------------------------------------------------- |
| `Libro`      | Título, autor, ISBN y disponibilidad                    |
| `Usuario`    | Nombre e identificador del usuario                      |
| `Prestamo`   | Relaciona usuario, libro y fecha del préstamo           |
| `Biblioteca` | Agrega libros, presta, devuelve y lista préstamos       |
| `Main`       | Demo de ejecución del flujo completo                    |

## ✨ Funcionalidades

- Agregar y listar libros disponibles
- Prestar un libro a un usuario (valida que no esté ya prestado)
- Devolver libros y actualizar disponibilidad
- Mostrar el historial de préstamos

## ▶️ Cómo ejecutarlo

```bash
javac biblioteca/*.java
java biblioteca.Main
```

---

Hecho por **Miguel Zapata Jiménez** · [@mzapatadevv](https://github.com/mzapatadevv)
