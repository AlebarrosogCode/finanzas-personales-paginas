# finanzas-personales-paginas

Paginas publicas de la aplicacion personal `finanzas-personales`.

Existen por dos motivos concretos:

1. **Enable Banking exige** una Privacy URL y una Terms URL para registrar una
   aplicacion de produccion. No son opcionales ni en modo restringido.
2. **`cb.html` es el destino del redirect** de la autorizacion PSD2. No envia el
   codigo a ninguna parte: lo lee de la barra de direcciones y lo muestra para
   copiarlo a mano. Un codigo de autorizacion que viaja a un servidor ajeno es un
   codigo comprometido.

Aqui no hay nada sensible y nunca lo habra. Las credenciales, la clave privada y
los movimientos bancarios viven fuera de este repositorio y fuera de cualquier
repositorio.

| Fichero | Para que |
|---|---|
| `privacidad.html` | Privacy URL |
| `terminos.html` | Terms URL |
| `cb.html` | Destino del redirect de Enable Banking |
| `index.html` | Portada |
