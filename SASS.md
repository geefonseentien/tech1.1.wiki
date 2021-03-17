Sass bestaat uit twee syntaxis. De oorspronkelijke syntaxis, "de ingesprongen syntaxis" genoemd, gebruikt een syntaxis die lijkt op Haml. Het gebruikt inspringing om codeblokken te scheiden en tekens voor nieuwe regels om regels te scheiden. De nieuwere syntaxis, "SCSS" (Sassy CSS), gebruikt blokopmaak zoals die van CSS. Het gebruikt accolades om codeblokken aan te duiden en puntkomma's om regels binnen een blok te scheiden. De ingesprongen syntaxis en SCSS-bestanden krijgen traditioneel respectievelijk de extensies .sass en .scss.

Wij maken gebruik van de nieuwere syntaxis .scss

Hieronder zie je een voorbeeld van nesten:

```
table.hl {
  margin: 2em 0;
  td.ln {
    text-align: right;
  }
}

li {
  font: {
    family: serif;
    weight: bold;
    size: 1.3em;
  }
```

Hieronder zie je een voorbeeld van variabelen:

```
$primary-color: #3bbfce;
$margin: 16px;

.content-navigation {
  border-color: $primary-color;
  color: darken($primary-color, 10%);
}

.border {
  padding: $margin / 2;
  margin: $margin / 2;
  border-color: $primary-color;
}
```