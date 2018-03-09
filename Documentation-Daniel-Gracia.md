<html>
 <h1>API AJAXREQUEST </h1>
    <table border="1" class="wikitable" style="border-collapse:collapse;">
<tbody><tr>
<th colspan="3"> GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="http://localhost:8000/api/ajaxRequest">http://localhost:8000/api/ajaxRequest</a>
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
<td> identificador de la sala dentro de la base de datos</td></tr>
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
<td> name
</td>
<td> String
</td>
<td> Nombre del usuario que ha escrito ese mensaje
</td></tr>
<tr>
<td> descripcion
</td>
<td> String
</td>
<td> Mensaje que ha escrito el usuario
</td></tr>
<tr>
<td> created_at
</td>
<td> Timestamp
</td>
<td> Hora de este mensaje.
</td></tr>
<tr>
<td> color
</td>
<td> String
</td>
<td> Color de usuario para asignarlo a su nombre.
</td></tr>
</tbody></table>


<h1>API AJAXREQUEST - CREAR MENSAJE </h1>
    <table border="1" class="wikitable" style="border-collapse:collapse;">
<tbody><tr>
<th colspan="3"> GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a rel="nofollow" target="_blank" class="external free" href="http://localhost:8000/servicios/xat/crearMensaje/{$mensaje}">http://localhost:8000/servicios/xat/crearMensaje/{$mensaje}</a>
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
<td> identificador de la sala dentro de la base de datos</td></tr>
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
<td> name
</td>
<td> String
</td>
<td> Nombre del usuario que ha escrito ese mensaje
</td></tr>
<tr>
<td> descripcion
</td>
<td> String
</td>
<td> Mensaje que ha escrito el usuario
</td></tr>
<tr>
<td> created_at
</td>
<td> Timestamp
</td>
<td> Hora de este mensaje.
</td></tr>
<tr>
<td> color
</td>
<td> String
</td>
<td> Color de usuario para asignarlo a su nombre.
</td></tr>
</tbody></table>



</html>