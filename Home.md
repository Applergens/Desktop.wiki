## Manual de usuario
Al iniciar la aplicación nos encontramos con un LOGIN de Restaurante.

Para tener una cuenta es necesario haber enviado una solicitud a la plataforma y que esta haya sido aceptada.

* Para iniciar sesión:
   - Llenamos los campos código y contraseña.
   - Clic en "Entrar".
Se nos abrirá un menú con 3 opciones:
* Gestionar Platos:
  - Aparece una lista de todos los platos del Restaurante, con 3 botones:

    + Crear Plato: 
      > Se abre una ventana con un campo para introducir el nombre del plato y 2 listas de ingredientes, una lista con todos y la otra 
                   corresponde a los ingredientes que tiene el plato, con botones para añadir o quitar ingredientes.
    + Editar Plato: 
      > Si hay un plato seleccionado en la lista, se abre una ventana con la información del plato y las listas de ingredientes 
                    disponibles e ingredientes del plato, con botones para añadirlos o quitarlos.
    + Eliminar Plato: 
      > Si hay un plato seleccionado en la lista, se pide confirmación para borrarlo.
* Consultar Ingredientes:
  - Aparece una lista de todos los ingredientes disponibles, con 2 columnas:

    + Ingredientes: 
      > Nombre del ingrediente.
    + Alérgenos: 
      > Si el ingrediente tiene un alérgeno, se muestra el correspondiente.

* Perfil:
  - Aparecen los datos del Restaurante, con 2 campos editables (teléfono y dirección) con 3 botones:

    + Modificar Contraseña: 
      > Aparecen una alerta de confirmación preguntando si de verdad quieres cambiar la contraseña. En caso afirmativo, aparecen 2 campos para introducir la nueva contraseña.
    + Modificar Teléfono: 
      > Si el campo teléfono ha sido modificado y se pulsa el botón, se actualiza la información del restaurante.
    + Modificar Dirección: 
      > Si el campo dirección ha sido modificado y se pulsa el botón, se actualiza la información del restaurante.

## Tecnologías implementadas
* Java: Código ejecutable de la aplicación.
* JavaFX: Para la parte visual de la aplicación.

## Librerías utilizadas
* Gson: Librería utilizada para la serialización y deserialización entre objetos Java y su representación en JSON.