<html>
<h1>API AJAXREQUEST - COMPROBAR MENSAJE </h1>
    <table border="1" class="wikitable" style="border-collapse:collapse;">
<tbody><tr>
<th colspan="3"> GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="http://localhost:8000/servicios/xat/comprobarMensajes/{id}/{fecha}">http://localhost:8000/servicios/xat/comprobarMensajes/{id}/{fecha}</a>
</th></tr>
<tr>
<th colspan="3"> REQUEST (entrada <i>plain text</i>)
</th></tr>
<tr>
<th> Paràmetre</th>
<th> Valor</th>
<th> Comentari</th></tr>
<tr>
<td> id</td>
<td> Integer</td>
<td> Id del mensaje que se va a comprobar.</td></tr>
<tr>
<td> fecha</td>
<td> Timestamp "aware"</td>
<td> Fecha del último mensaje recibido del servidor.</td></tr>
<tr>
<th colspan="3"> RESPONSE (JSON)
</th></tr>
<tr>
<th> Paràmetre
</th>
<th> Valor
</th>
<th> Acció
</th></tr>
<tr>
<td> id_sala
</td>
<td> Integer
</td>
<td> Id de la sala seleccionada por el usuario.
</td></tr>
<tr>
<td> name
</td>
<td> String
</td>
<td> Nombre del usuario creador del mensaje
</td></tr>
<tr>
<td> descripcion
</td>
<td> String
</td>
<td> Contenido del mensaje.
</td></tr>
<tr>
<td> created_at
</td>
<td> Timestamp "aware"
</td>
<td> Fecha en la que fue creado/enviado el mensaje.
</td></tr>
<tr>
<td> color
</td>
<td> String
</td>
<td> Color que identifica al usuario.
</td></tr>
</tbody></table>
</html>