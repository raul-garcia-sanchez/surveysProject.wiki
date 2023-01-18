### La font de text utilitzada es:
* Courier
* En cas de no existir el Courier en el navegador, utilitzem el New Courier.
* I en cas de no existir cap dels 2, fem servir el Monospace.
### La paleta de colors escollida és la següent:
* **Blau Fosc (#29b6f6)**: Header i butons de login.
* **Gris (#e0e0e0)**: Titols de taula i butons admin.
* **Gris Clar (#e0dfdf)**: Fons de la pagina
* **Taronja (#ff9800)**: Footer
* **Blanc (#ffff)**: Fons dels contenidors principals.
### Base de dades
![surveys_database_good (1) drawio](https://user-images.githubusercontent.com/77339246/213298618-3f2b7995-a28f-4cf0-9b80-b021c6eb703e.png)
En el disseny de la nostre base de dades consten 9 taules:
* **Usuaris**: Guardem tots els usuaris de l'aplicació (professors i administradors).
* **Alumne**: Desem els usuaris que són alumnes.
* **Invitacions**: Emmagatzemem l'alumne i la enquesta a la que té accés.
* **Enquestes**: Emmagatzemem el professor a la que està associada, el títol, la data d'inici i la data a la que es tanca.
* **Enquestes dels professors**: Guardem el professor i l'estudiant.
* **Respostes**: Guardem l'enquesta, l'estudiant, la pregunta, la opció i en cas que sigui una resposta de camp obert, emmagatzemarem aquesta resposta i si és opció númerica guardarem la resposta en un altre camp.
* **Preguntes**: Guardem l'enquesta, el títol, el tipus i si està activa o no.
* **Opcions**: Guardarem la pregunta.

### Wireframes
![Wireframe2](https://user-images.githubusercontent.com/53744490/213296778-3a3bb6c6-3513-4ae4-a656-e1e411a3238e.jpg)
