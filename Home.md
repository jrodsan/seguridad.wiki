# Firma digital con gpg
## 1. Selecciona un documento pdf y encríptalo y fírmalo (opción –sign). Envíalo a un compañero, que debe en primer lugar verificar la firma y posteriormente descifrar el documento.
Cifraremos un archivo en este caso el mismo pdf de la practica
**gpg -c archivo.pdf**

 <p align="center">
    <img src="imgu4/10.png" width="auto" >
</p>
una vez lo tengamos encriptado lo firmaremos.
Antes de hacer nada deberemos asegurarnos de que tenemos alguna clave privada con elsifuiente  comando

**gpg --list-secret-keys**
en el caso de no tener usariamos **gpg --gen-key** para generar una, te pedira el nombre real , un correo electronico  y escribir tu contraseña

una vez ya lo tengamos podemos proceder a firmar
