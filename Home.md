# ¡Bienvenidos a la wiki de neopdf!

## ¿Por dónde comenzamos?

Sería recomendable utilizar la librería [neofactura](https://github.com/neocomplexx/neofactura) para conectarse a AFIP y emitir el comprobante. Luego de emitido el comprobante ya sea con esta librería o con una propia, deberíamos enviarle al generador de pdf (neopdf) los datos del comprobante para que pueda generarlo.

## ¿Cómo le enviamos los datos a neopdf?

`$pdf = new PDFVoucher($voucher, $config);`

`$pdf->emitirPDF($logo_path);`

`pdf->Output("nombre_archivo.pdf");`

**$voucher** sería el mismo arreglo que enviamos a neofactura para obtener el CAE.
**$logo_path** es una ruta para el logo del comercio
**$config** son datos generales que se muestran en la factura referidos al comercio, las key de este arreglo serían:

* "TRADE_SOCIAL_REASON": Razón social
* "TRADE_CUIT": CUIT del emisor
* "TRADE_ADDRESS": Domicilio comercial
* "TRADE_TAX_CONDITION": Condición frente al IVA
* "TRADE_INIT_ACTIVITY": Fecha de inicio de actividades

La instrucción **Output** fuerza una descarga en el navegador.