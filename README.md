# 👣 Medidor MiniPasos

Web app para medir el pie de los chicos con una foto y recomendar el talle exacto de calzado infantil (sistema argentino, talles 16 al 42).

Pensada para la tienda online de **MiniPasos** (Tienda Nube) y para atención por WhatsApp: el cliente abre el link, mide el pie y vuelve a la tienda con su talle.

🔗 **App en vivo:** https://controlesmp.github.io/Medidor/

---

## ✨ Funcionalidades

- **Foto de costado**: el pie va en el medio de una hoja A4 y se saca una foto bastante desde arriba (unos 60°) desde el lado del dedo gordo, con una cámara que guía la distancia (marco, avisos y bip).
- **3 puntas + 1 estimada**: se marcan las 2 puntas de la hoja más cercanas y la de atrás del lado de los dedos; la que tapa la pierna se calcula sola (usando la distancia focal que guarda la foto, o la típica de un celular). Si se ve, se puede ajustar y la medida usa las 4.
- **Ajuste a pantalla completa** con cruces, escuadras y lupa de precisión. Zoom libre: pellizcar para acercar/alejar, arrastrar la foto para moverla, botones + / − y "Encuadrar hoja".
- **Medición con lápiz y regla**: placa de 4 pasos (contorno con el lápiz a 45°) y carga de los cm.
- **Datos opcionales**: talle que usa ahora y cm que recuerdan. No cambian la medida: se usan para chequear el resultado, junto con la edad.
- **Estimación sin medir**: según los cm recordados, el talle actual o la edad.
- **Ajuste por horma** del artículo vía parámetro en el link y **botón de retorno** a la tienda.
- **Conversor de talles** (aparte del medidor, desde la portada): de Europa, EE.UU. (niños C, niños grandes Y, mujer, hombre) y Reino Unido a talle argentino, y al revés, con tabla completa. Convierte pasando por el largo del pie; calibrado con tablas de Lacoste y New Balance.
- **100 % en el navegador**: no sube fotos a ningún servidor.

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

1. Hoja A4 en el piso; el chico parado descalzo con el pie en el medio y a lo largo de la hoja, y el otro pie un paso atrás (fuera de la hoja).
2. El adulto se pone del lado del dedo gordo, en cuclillas, con el celular a unos 45 cm del pie.
3. Celular apuntando bastante desde arriba (unos 60°), con las 2 puntas cercanas de la hoja y la de atrás del lado de los dedos a la vista.

Precisión esperada (simulación): ±0,3 cm con las 4 puntas; ±0,5 cm aprox. con una estimada.

---

## 🛠️ Tecnología

- HTML + CSS + JavaScript puro, en un solo archivo (`index.html`).
- Sin dependencias ni build.
- Cámara con guía (`getUserMedia`): marco, detección en vivo de la hoja para avisar si está lejos o cerca, chequeo del ángulo con el sensor y bip cuando está lista. Alternativa: cámara nativa o galería (con lectura de la distancia focal del EXIF).
- Corrección de perspectiva por homografía; estimación de la 4ª punta resolviendo la pose de la cámara.
- Hosting: GitHub Pages.

---

## 🗺️ Próximos pasos

- [ ] Guardar las mediciones (edad, tipo de pie, medida, talle, producto) para estadísticas de recompra.
- [ ] Integración directa con Tienda Nube (seleccionar el talle en el producto).
- [ ] Mejorar la detección automática del pie.
- [ ] Bot de WhatsApp que envíe el link automáticamente.

---

© MiniPasos — Martínez, Buenos Aires, Argentina
