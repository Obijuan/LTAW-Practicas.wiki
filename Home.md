> [!WARNING]  
> Estudiante en prácticas!

# Contenidos

* [TODO](#todo) 
* [HTML](#html)  
* [STL](#stl)
* [Fórmulas](#f%C3%B3rmulas)  
* [Pruebas](#pruebas)  


# TODO
Por hacer:

* Portada o cabecera general (para saber en qué lugar de la wiki estamos)
* Índice de contenido: Enlaces a las diferentes secciones de la página principal
* Breve CV sobre ti (no pongas datos personales), pero sí puedes poner enlaces a tus redes sociales u otras páginas personales
* Descripción técnica del equipo que estás usando para la realización de las prácticas: Hardware, S.O, periféricos...
* Enlaces: Recopilación de enlaces externos que consideres imporatntes, relacionados con la información contenida en esta página principal
* Licencia: Para indicar las condiciones de uso del material incluido en la documentación. (Ej. yo en mis documentaciones utilizo la licencia libre CC-By-SA)

La wiki se hará usando Markdown. La página principal deberá incluir los siguientes elementos de Markdown:

* Listas de items
* Encabezados al menos a 2 niveles
* Imágenes
* Enlaces
* Texto en negrita y en cursiva
* Al menos una tabla

Las imágenes usadas en la documentación de cada prácticas se situarán en la carpeta wiki que se creará dentro de cada práctica.

# HTML

<details>
  <summary>Más información</summary>
  Esta información aparece al desplagarse....
</details>

 <table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
</table> 

<p style="color:red;">A red paragraph.</p> 

 <form>
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname">
</form> 

# STL

```stl
solid Mesh
  facet normal -1 0 0
    outer loop
      vertex 0 0 0
      vertex 0 0 10
      vertex 0 10 0
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 0 10 0
      vertex 0 0 10
      vertex 0 10 10
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 10 0 10
      vertex 10 0 0
      vertex 10 10 0
    endloop
  endfacet
  facet normal 1 -0 0
    outer loop
      vertex 10 0 10
      vertex 10 10 0
      vertex 10 10 10
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 10 0 0
      vertex 10 0 10
      vertex 0 0 0
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex 0 0 0
      vertex 10 0 10
      vertex 0 0 10
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 10 10 10
      vertex 10 10 0
      vertex 0 10 0
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 10 10 10
      vertex 0 10 0
      vertex 0 10 10
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 10 0
      vertex 10 10 0
      vertex 0 0 0
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex 0 0 0
      vertex 10 10 0
      vertex 10 0 0
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 10 10 10
      vertex 0 10 10
      vertex 0 0 10
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 10 10 10
      vertex 0 0 10
      vertex 10 0 10
    endloop
  endfacet
endsolid Mesh
```

# Fórmulas

$F = G \left( \frac{m_1 m_2}{r^2} \right)$  

# Pruebas

ola ke ase... wiki o ke ase!!!

Poner texto en **negrita**

![](https://github.com/Obijuan/LTAW-Practicas/blob/main/P0/Ejercicio2-img1.gif)


![ERROR](https://github.com/Obijuan/LTAW-Practicas/blob/main/P0/Ejercicio2-img1.gif)