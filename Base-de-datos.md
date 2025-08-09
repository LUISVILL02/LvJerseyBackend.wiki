
La base de datos de **LVJersey** está diseñada para gestionar camisetas, usuarios, pedidos, valoraciones y personalizaciones.  
A continuación se documenta cada tabla y cómo se relaciona con las demás.

![LVJersey Db](https://github.com/user-attachments/assets/d3996c45-a737-4127-86cf-bdfde02694f7)


---

### 1. **Jersey**
Contiene la información principal de cada camiseta.
- **Relaciones:**
  - 1:N con **Sizes** (tallas disponibles).
  - N:M con **Category** vía `Categories_jerseys`.
  - N:M con **Patches** vía `Patches_jerseys`.
  - N:M con **Files** vía `Files_jerseys`.
  - N:M con **Users** vía `Favorites`.
  - 1:N con **Items_carts** y **Items_order** (jerseys comprados).
  - 1:N con **Reviews** y **Criterias**.

---

### 2. **Sizes**
Tallas asociadas a un jersey.
- **Relaciones:**
  - FK a **Jersey** (cada talla pertenece a un jersey).

---

### 3. **Category** y **Categories_jerseys**
Gestión de categorías.
- **Category:** Define categorías (ej. Selección, Club, Retro).
- **Categories_jerseys:** Tabla intermedia N:M entre **Category** y **Jersey**.

---

### 4. **Patches**
Parches que se pueden agregar a un jersey.
- **Relaciones:**
  - N:M con **Jersey** vía `Patches_jerseys`.
  - N:M con **Files** vía `Files_patches`.
  - N:M con ítems de carrito vía `Items_patches_jers`.
  - N:M con ítems de pedido vía `Items_patches_jers_order`.

---

### 5. **Files**
Archivos (imágenes) asociados a jerseys o parches.
- **Relaciones:**
  - N:M con **Jersey** vía `Files_jerseys`.
  - N:M con **Patches** vía `Files_patches`.
  - FK opcional a **Reviews** (archivo de reseña).

---

### 6. **Files_jerseys**
Tabla intermedia N:M entre **Files** y **Jersey**.

---

### 7. **Files_patches**
Tabla intermedia N:M entre **Files** y **Patches**.

---

### 8. **Patches_jerseys**
Tabla intermedia N:M entre **Patches** y **Jersey**.

---

### 9. **Reviews**
Comentarios generales sobre un jersey hechos por un usuario.
- **Relaciones:**
  - FK a **Jersey**.
  - FK a **Users**.
  - 1:N con **Criterias** (criterios de valoración).
  - Puede estar relacionado con **Files** (archivos asociados a la reseña).

---

### 10. **Criterias**
Valoraciones numéricas (0 a 5) y comentarios por criterio.
- **Relaciones:**
  - FK a **Reviews** (jersey y usuario).

---

### 11. **Users**
Información de usuarios.
- **Relaciones:**
  - 1:N con **Adresses**, **Shopping_cart**, **Order**, **Reviews**, **Criterias**.
  - N:M con **Jersey** vía **Favorites**.

---

### 12. **Adresses**
Direcciones asociadas a un usuario.
- **Relaciones:**
  - FK a **Users**.

---

### 13. **Favorites**
Relación N:M entre usuarios y jerseys que marcaron como favoritos.

---

### 14. **Shopping_cart**
Carrito de compras de un usuario.
- **Relaciones:**
  - FK a **Users**.
  - 1:N con **Items_carts**.

---

### 15. **Items_carts**
Ítems dentro de un carrito.
- **Relaciones:**
  - FK a **Jersey**.
  - FK a **Shopping_cart**.
  - N:M con **Patches** vía `Items_patches_jers`.

---

### 16. **Items_patches_jers**
Relaciona un ítem de carrito con uno o más parches.
- **Relaciones:**
  - FK a **Items_carts**.
  - FK a **Patches**.

---

### 17. **Shipping_method**
Lista de métodos de envío disponibles.
- **Relaciones:**
  - 1:N con **Order**.

---

### 18. **Payment_method**
Lista de métodos de pago disponibles.
- **Relaciones:**
  - 1:N con **Order**.

---

### 19. **Order**
Pedidos confirmados.
- **Relaciones:**
  - FK a **Users**, **Shipping_method**, **Payment_method**.
  - 1:N con **Items_order**.

---

### 20. **Items_order**
Ítems dentro de un pedido.
- **Relaciones:**
  - FK a **Jersey**.
  - FK a **Order**.
  - N:M con **Patches** vía `Items_patches_jers_order`.

---

### 21. **Items_patches_jers_order**
Relaciona ítems de pedido con parches.
- **Relaciones:**
  - FK a **Items_order**.
  - FK a **Patches**.

---

**Resumen de diseño:**
El modelo de datos está preparado para:
- Manejar inventario y tallas.
- Asignar múltiples categorías y parches a un jersey.
- Gestionar archivos y medios asociados.
- Soportar valoraciones y criterios de calidad.
- Controlar el flujo completo de compra: carrito → pedido → entrega.
- Permitir personalizaciones (nombre/número, parches) en cada ítem.
