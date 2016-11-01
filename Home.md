
## Como configurar a largura da barra lateral em aplicações GTK

### gtk 2.0
1. Criar o arquivo **.gtkrc-2.0** no diretório do usuário.

2. Inserir o seguinte conteúdo:

```js
style "myscrollbar"
{
     GtkScrollbar::slider-width=20
}
class "GtkScrollbar" style "myscrollbar"
```

### gtk 3.0
1. Criar o arquivo **gtk-widgets.css** dentro do sub-diretório **.config/gtk-3.0/**, no diretório do usuário.

2. Inserir o seguinte conteúdo:

```js
.scrollbar
{
        -GtkRange-slider-width: 20;
}
```

