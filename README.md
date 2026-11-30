# 👣 Medidor MiniPasos

Web app para medir el pie de los chicos con una foto y recomendar el talle exacto de calzado infantil (sistema argentino, talles 16 al 42).

Pensada para la tienda online de **MiniPasos** (Tienda Nube) y para atención por WhatsApp: el cliente abre el link, mide el pie y vuelve a la tienda con su talle.

🔗 **App en vivo:** https://controlesmp.github.io/Medidor/

---

## ✨ Funcionalidades

- **Medición con foto**: usa una hoja A4 (21 × 29,7 cm) como referencia de escala.
- **Cámara guiada**: marco en pantalla para ubicar la hoja, nivel de burbuja para el ángulo, sonido y vibración cuando el teléfono está derecho.
- **Corrección de perspectiva**: homografía con las 4 esquinas de la hoja, así la medida es correcta aunque la foto esté un poco inclinada.
- **Detección automática** de la hoja y del pie (talón y punta), con ajuste manual mediante cruces y lupa de precisión.
- **Validación de calidad**: avisa si la hoja no se distingue bien y conviene repetir la foto.
- **Medida manual**: si ya midieron con regla, se ingresa el largo en cm.
- **Estimación por edad**: si no pueden medir, sugiere 2 talles orientativos según la edad (de 9 meses a 12 años; +12 años no se recomienda sin medir).
- **Ajuste por horma** del artículo vía parámetro en el link.
- **Botón de retorno** a la tienda con el talle recomendado.
- **100 % en el navegador**: no sube fotos a ningún servidor, no requiere instalación.

---

## 🧮 Cálculo del talle

```
Largo total = largo del pie + plus por tipo de pie + ajuste por horma
Talle       = redondear(largo total × 1,5)
```

| Tipo de pie | Plus      |
|-------------|-----------|
| Delgado     | +0,5 cm   |
| Normal      | +1,0 cm   |
| Ancho       | +1,0 cm   |

| Horma del artículo | Ajuste    |
|--------------------|-----------|
| Chica              | +0,5 cm   |
| Normal (default)   | 0         |
| Grande             | −0,5 cm   |

Ejemplo: pie de 12,5 cm + 1 cm (normal) = 13,5 cm → **talle 20**.

---

## 🔗 Parámetros del link

Todos son opcionales:

| Parámetro    | Valores                       | Uso                                         |
|--------------|-------------------------------|---------------------------------------------|
| `horma`      | `chica` / `normal` / `grande` | Ajuste interno según el artículo            |
| `return_url` | URL de la tienda              | Activa el botón "Volver a la tienda"        |
| `producto`   | Nombre del artículo           | Muestra para qué producto se está midiendo  |

Ejemplo para WhatsApp:

```
https://controlesmp.github.io/Medidor/?horma=chica&producto=Zapatilla%20Kids&return_url=https://TUTIENDA.mitiendanube.com
```

(Los espacios en `producto` se escriben como `%20`.)

---

## 📸 Recomendaciones para la foto

1. Hoja A4 blanca en el piso, **sobre fondo oscuro** si el piso es claro.
2. Chico descalzo o con media, **talón pegado al borde inferior** de la hoja y el pie completo adentro.
3. Foto **desde arriba, bien derecha**, con las 4 esquinas de la hoja visibles.

---

## 🛠️ Tecnología

- HTML + CSS + JavaScript puro, en un solo archivo (`index.html`).
- Sin dependencias ni build.
- Cámara: `getUserMedia` + sensor de orientación (`deviceorientation`).
- Sonidos: Web Audio API.
- Hosting: GitHub Pages.

---

## 🗺️ Próximos pasos

- [ ] Guardar las mediciones (edad, tipo de pie, medida, talle, producto) para estadísticas de recompra.
- [ ] Integración directa con Tienda Nube (seleccionar el talle en el producto).
- [ ] Mejorar la detección automática del pie.
- [ ] Bot de WhatsApp que envíe el link automáticamente.

---

© MiniPasos — Martínez, Buenos Aires, Argentina
