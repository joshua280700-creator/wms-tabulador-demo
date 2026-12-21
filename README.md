# WMS VegXpress — Tabulador con escaneo (demo)

Ejemplo para ver cómo funcionaría el registro de entrada de tarimas con escaneo, sin tocar datos reales ni Google Sheets.

## Cómo se agrupa por folio

Cada llegada de producto toma un folio consecutivo y se sabe cuántas tarimas trae. Ejemplo: folio **7445**, certificación **N**, **4 tarimas**.

En captura se imprimen las etiquetas del grupo:

- `7445N-1`
- `7445N-2`
- `7445N-3`
- `7445N-4`

El código no trae producto ni pesos, pero sí trae tres datos escritos: folio, certificación y número de tarima.

## Flujo en descarga

1. Se escanea la etiqueta con la cámara del celular (o se escribe el código).
2. El tabulador llena solo Folio Master, Certificación y Tarima #, bloqueados.
3. La primera tarima del grupo captura producto, fecha, tipo de caja y tipo de tarima.
4. Las siguientes tarimas del mismo folio heredan esos datos: solo se captura peso bruto y cantidad de cajas.
5. El peso neto se calcula solo con las taras actuales.
6. Al registrar, la tarima pasa a registrada. Si se escanea otra vez, el duplicado se bloquea.
7. Como se conoce el total del grupo, la pantalla muestra el avance: registradas y faltantes por número.

## Taras usadas

- Caja: Morelia 2.0 kg, Naylea 0.850 kg, Limonera 0.780 kg, Arpilla 0 kg.
- Tarima: azul 23 kg, 2da 12 kg.
- Neto = bruto − (cajas × tara de caja) − tara de tarima.

## Probar

Abre `index.html` o la página publicada y prueba con `7445N-1`, luego `7445N-3`: avisa que falta la 2. Repite un código ya registrado para ver el bloqueo de duplicado.
