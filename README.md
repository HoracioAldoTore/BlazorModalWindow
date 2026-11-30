# BlazorModalWindow

Componente ventana modal reutilizable, estilo Windows para aplicaciones **Blazor**, desarrollado en C# sin dependencias de librerías de interfaz externas.

## Características principales

* **Renderizado condicional:** el modal solo se incorpora al DOM cuando `IsVisible` es `true`, evitando sobrecarga innecesaria mientras está cerrado.
* **Contenido flexible (`ChildContent`):** permite inyectar cualquier marcado HTML, formularios o componentes Blazor dentro del cuerpo de la ventana.
* **Comunicación padre-hijo desacoplada:** notifica el cierre mediante `EventCallback` (`OnClose`), facilitando la sincronización de estado en el componente contenedor.
* **Aislamiento de estilos (CSS Isolation):** toda la estética de ventana estilo Windows 10/11 (barra de título, botón de cierre rojo al pasar el cursor, backdrop translúcido y sombras) está encapsulada en `ModalWindow.razor.css` para no interferir con los estilos globales del proyecto.

---

## Estructura del proyecto

```text
BlazorModalWindow/
├── Components/
│   ├── ModalWindow.razor       # Marcado, parámetros y lógica del componente modal
│   └── ModalWindow.razor.css   # Estilos aislados (backdrop, ventana, barra de título y cuerpo)
└── Pages/
    └── Index.razor             # Ejemplo de integración y uso del componente
```

---

## Parámetros del componente `ModalWindow`

| Parámetro | Tipo | Valor por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `IsVisible` | `bool` | `false` | Controla si la ventana modal se muestra o permanece oculta en pantalla. |
| `Titulo` | `string` | `"Ventana"` | Texto que se renderiza en la barra de título superior del modal. |
| `ChildContent` | `RenderFragment?` | `null` | Contenido interno que se renderiza dentro de `.win-body`. |
| `OnClose` | `EventCallback` | — | Evento disparado al cerrar el modal desde el botón `✕` para actualizar el estado en el componente padre. |

---

## Ejemplo de uso

En una página o componente padre (como `Pages/Index.razor`), vinculá la visibilidad y el evento de cierre a una variable booleana local:

```razor
@page "/"

<ModalWindow IsVisible="@isVisible" OnClose="WindowClose" Titulo="Ingrese un dato">
    <InputText @bind-Value="Nombre" class="form-control" id="txtNombre" placeholder="Presiona enter"/>
</ModalWindow>

<button @onclick="Change">
    Open
</button>

<br />
@Nombre

@code {
    private string Nombre { get; set; } = string.Empty;
    private bool isVisible { get; set; } = false;

    private void Change()
    {
        isVisible = true;
    }

    private void WindowClose()
    {
        isVisible = false;
    }
}
```

---

## Análisis técnico del componente

1. **Control de propagación de eventos (`@onclick:stopPropagation="true"`):** la ventana `.win-window` detiene el burbujeo de clics hacia el contenedor padre `.win-modal-backdrop`. Esto evita que interactuar con inputs o botones dentro del modal dispare por accidente un cierre asociado al fondo oscuro.
2. **Encapsulamiento visual:** mediante el archivo `.razor.css`, Blazor aplica atributos de ámbito (*scope*) automáticamente sobre `.win-modal-backdrop`, `.win-window`, `.win-titlebar`, `.win-controls` y `.win-body`, logrando un componente autocontenido y fácil de trasladar a otros proyectos.
3. **Nota sobre `CerrarAlFondo()`:** el componente incluye el método auxiliar `CerrarAlFondo()` listo para vincularse con `@onclick="CerrarAlFondo"` en el `div` `.win-modal-backdrop` en caso de querer habilitar el cierre haciendo clic fuera de la ventana.

---

## Requisitos y ejecución

* **.NET / Blazor** (compatible con Visual Studio 2022 / 2026 o .NET CLI).
* Cloná el repositorio, abrí la solución `BlazorModalWindow.sln` y ejecutá el proyecto:

```bash
git clone [https://github.com/HoracioAldoTore/BlazorModalWindow.git](https://github.com/HoracioAldoTore/BlazorModalWindow.git)
cd BlazorModalWindow
dotnet run
```

## Recursos relacionados

* **Demostración en video:** [Ver Short en YouTube](https://www.youtube.com/shorts/JaMTYDsWWOk)
* **Curso práctico:** [Componentización práctica en Blazor con C#](https://sucuchito.app/programatore/productos/curso-de-componentizacion-practica-en-blazor-con-csharp)