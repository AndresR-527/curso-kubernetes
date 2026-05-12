# 📝 Guía: Entidades JPA con Kotlin en Spring Boot

Este documento resume las mejores prácticas para definir modelos de dominio (Entidades JPA) utilizando Kotlin en un ecosistema Spring Boot.

## 1. ¿Qué tipo de clase usar?

Para entidades JPA, la opción correcta es utilizar una **`class` tradicional**.

* 🚫 **`data class` (No recomendado):** Aunque su sintaxis es concisa, autogenera métodos (`equals()`, `hashCode()`, `toString()`) que evalúan todas las propiedades. En JPA, esto provoca la inicialización no deseada de relaciones perezosas (Lazy Loading), generando consultas N+1 a la base de datos o bucles infinitos.
* 🚫 **`enum class` (Incorrecto):** Solo debe usarse para conjuntos fijos de constantes (ej. Roles), no para registros dinámicos de base de datos.
* ✅ **`class` (Recomendado):** Permite un control manual sobre los métodos de la clase, asegurando la compatibilidad con el manejo de proxies de Hibernate.

## 2. Mutabilidad y Visibilidad en Kotlin

Al definir los atributos de la entidad, debemos entender la diferencia entre mutabilidad (`val`/`var`) y visibilidad (`private`).

### `val` vs `var` (Mutabilidad)
* **`val` (Value):** Es inmutable (solo lectura), equivalente a `final` en Java. Se usa para atributos que no deben cambiar tras ser asignados, como el **ID** de la base de datos.
* **`var` (Variable):** Es mutable. Se usa para atributos cuyo estado puede ser actualizado durante el ciclo de vida del objeto (ej. `username`, `password`, `email`).

### El uso de `private` (Encapsulación)
En Kotlin **no es necesario (ni recomendable) declarar los atributos de la entidad como `private`**.

Por defecto, las propiedades en Kotlin son `public`. Sin embargo, a nivel de bytecode, Kotlin genera automáticamente:
1. Un campo real `private`.
2. Un método público `get()`.
3. Un método público `set()` (solo para los `var`).

Si usas `private var password`, estarás bloqueando tus propios *getters* y *setters*, impidiendo que tu lógica de negocio (Servicios) pueda leer o modificar ese dato.

## 3. Implementación de Referencia

A continuación, la estructura recomendada para la entidad `Usuario`:

```kotlin
import jakarta.persistence.Column
import jakarta.persistence.Entity
import jakarta.persistence.GeneratedValue
import jakarta.persistence.GenerationType
import jakarta.persistence.Id
import jakarta.persistence.Table

@Entity
@Table(name = "users") // Se evita "user" por ser palabra reservada en SQL
class Usuario(

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    val id: Long? = null,

    @Column(nullable = false, unique = true, length = 50)
    var username: String,

    @Column(nullable = false, unique = true, length = 100)
    var email: String,

    @Column(nullable = false)
    var password: String
) {
    // Es CRÍTICO basar el equals y hashCode ÚNICAMENTE en el ID
    // para evitar problemas con proxies de Hibernate y colecciones (Set/List)
    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (javaClass != other?.javaClass) return false
        other as Usuario
        return id != null && id == other.id
    }

    override fun hashCode(): Int {
        return javaClass.hashCode()
    }
}