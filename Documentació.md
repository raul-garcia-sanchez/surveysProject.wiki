### La font de text utilitzada es:
* Courier
* En cas de no existir el Courier en el navegador, utilitzem el New Courier.
* I en cas de no existir cap dels 2, fem servir el Monospace.
### La paleta de colors escollida és la següent:
* **Blau (#29b6f6)**: PONER PARA QUE LO USAMOS
* **Blau (#b3e5fc)**: PONER PARA QUE LO USAMOS
* **Gris (#e0e0e0)**: PONER PARA QUE LO USAMOS
* **Gris claro (#f9f9f9)**: PONER PARA QUE LO USAMOS
* **Taronja (#ff9800)**: PONER PARA QUE LO USAMOS
* **Blanc (#ffff)**: PONER PARA QUE LO USAMOS
### Base de dades
![surveys_database](https://user-images.githubusercontent.com/77339246/212734799-143e3ff6-5362-47c5-a9d8-b686b6b0dce5.png)
En el disseny de la nostre base de dades consten 9 taules:
* **Usuaris**: Guardem tots els usuaris de l'aplicació.
* **Admin**: Desem els usuaris que tenen el rol d'Admin.
* **Professor**: Desem els usuaris que tenen el rol de Professor.
* **Alumne**: Desem els usuaris que són alumnes.
* **Invitacions**: Emmagatzemem l'alumne i la enquesta a la que té accés.
* **Enquestes**: Emmagatzemem el professor a la que està associada, el títol, la data d'inici i la data a la que es tanca.
* **Respostes**: Guardem l'enquesta, l'estudiant, la pregunta, la opció i en cas que sigui una resposta de camp obert, emmagatzemarem aquesta resposta.
* **Preguntes**: Guardem l'enquesta, el títol i si està activa o no.
* **Opcions**: Guardarem la pregunta.
* **Opcions Simples**: Guardarem el text de la resposta de les preguntes que siguin radio button/checkboxes/dropdowns.
* **Opcions Númeriques**: Guardarem el número de satisfacció que seleccioni l'usuari.

### Wireframes
![Wireframe2](https://user-images.githubusercontent.com/53744490/213296778-3a3bb6c6-3513-4ae4-a656-e1e411a3238e.jpg)
