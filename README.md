<style>
.titleAlign{
    display: flex; 
    flex-flow: row wrap;
    justify-content: center;
    }

.titleFont{
    font-weight: bold; 
    font-size: 40px;
        }

.subtitleFont{
    font-weight: bold; 
    font-style: italic; 
    font-size: 30px;
        }

.article{
    text-align: justify;
    font-size: 15px;
    }

.listTextTitle{
    font-size: 15px;
    font-style: italic; 
    }

.listText{
    font-size: 14px;
    }

.subtitleCard{
    font-size:15px;
    font-style:italic;
}

.articleCard{
    text-align: justify;
    font-size: 13px;
    }

.card{
    border: 3px solid black;
    border-radius: 5%;
    padding: 10px;
    margin: 10px;
}

.card .content{
    display: flex;
    flex-direction: row;
    align-text: center;
}

</style>

<!--Title-->
<div>
    <div class="titleAlign">
        <p class="titleFont">Portafolio | Daniel Aguilar | Tester de Aplicaciones Web </p>
    </div>
</div>

<!--About Me-->
<div>
    <div>
        <p class="subtitleFont"> Hacerca de mi: </p>
    </div>
    <div>
        <p class="article">
            Hola, bienvenido a mi página, es un gusto tenerte aquí. Te platicaré un poco sobre mi trayectoria profesional. Soy ingeniero químico de carrera y 
            apasionado por la tecnología el cual tengo como objetivo profesional mejorar la calidad de vida de las personas
            lo que me ha llevado a 3 años de experiencia profecional como desarrollador de software y 1 año especializandome en el area de calidad de software  
            con el propósito de brindar a los usuarios <b>aplicaciones de calidad que cumplan con las expectativas deseadas</b>. 
        </p>
    </div>
    <div style="display: flex; flex-direction: row;">
        <div>
            <p class="listTextTitle"><img src="./assets/clipboard-data.svg" alt="clipboard" style="margin-right:10px;">Herramientas de testeo</p>
            <ul class="listText">
                <li>Redacción y análisis de requerimientos (historias de usuario y casos de uso</li>
                <li>Diseño y ejecución de casos de prueba</li>
                <li>Reportes de requerimientos y sugerencias de mejoras</li>
                <li>Implementación de técnicas de testing (partición de quivalencias, análisis de valores límites, tablas de desición, casos de uso)</li>
                <li>Pruebas de APIs con Postman (operaciones CRUD)</li>
                <li>Manejo de bases de datos con MySQL y SQL Server (modelo EER, creación de bases de datos y tablas, inserción de registros, consultas SQL)</li>
                <li>Reporte de errores con Jira</li>
            </ul>
        </div>
        <div>
            <p class="listTextTitle"><img src="./assets/tools.svg" alt="tools" style="margin-right:10px;">Lenguajes de programación y aplicaciones</p>
            <ul class="listText">
                <li>Python</li>
                <li>Selenium Web Driver</li>
                <li>Angular</li>
                <li>C#</li>
                <li>.Net</li>
                <li>Postman</li>
                <li>Jira</li>
                <li>SQL</li>
            </ul>
        </div>
        <div>
            <p class="listTextTitle"><img src="./assets/tools.svg" alt="skills" style="margin-right:10px;">Habilidades blandas</p>
            <ul class="listText">
                <li>Compromiso</li>
                <li>Trabajo enfocado al cliente</li>
                <li>Autodirigido</li>
                <li>Responsable</li>
                <li>Trabajo en equipo</li>
                <li>Puntual</li>
                <li>Enfoque en detalle</li>
            </ul>
        </div>
    </div>
</div>

<!--Video de presentación-->
<div>
<p class="subtitleFont">Video de presentación</p>
</div>

<!--Proyectos-->
<div>
    <div>
        <p class="subtitleFont">Proyectos</p>
    </div>
    <div class="card">
        <div class="content">
            <div>
                <p class="subtitleCard">Proyecto #1 Testing manual-funcional con casos de prueba.</p>
                <p class="articleCard">En este proyecto se realizó un plan de pruebas, redacción y análisis de historia de usuasrio
                diseño y ejecuación de casos de pruebas, reporte de defectos, sugerencias de mejoras, partición de equivalencias,
                análisis de valores límites y tablas de desición.
                </p>
            </div>
            <div class="imageProject">
                <img src="./assets/MercadoLibre.png" height="80px" width="80px" style="margin-left:10px;">
            </div>      
        </div>
        <div class="footer">
            <a href="./mercadoLibreProject.md">
            <button>Ir al proyecto</button>
            </a>
        </div>
    </div>
</div>


