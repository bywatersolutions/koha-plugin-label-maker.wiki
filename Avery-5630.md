Layout:
```css
html, body, div, span, h1 {
  margin: 0;
  padding: 0;
  border: 0;
}

body {
  width: 8.5in;
}

.page {
  padding-top: .5in; /* Height from top of page to top of first label row */
  margin-left: .25in; /* Width of gap from left of page to left edge of first label column */

  page-break-after: always;
  clear: left;
  display: block;
}

.label {
  width: 2.625in; /* Width of actual label */
  height: 1in; /* Height of actual label */
  margin-right: 0in; /* Distance between each column of labels */

  float: left;

  text-align: center;
  overflow: hidden;

  /* Uncomment for testing and debugging */
  outline: 1px dotted;
}

.page-break  {
  clear: left;
  display: block;
  page-break-after: always;
}
```

Template:
```html
[% FOREACH item IN items %]
    [% IF loop.index % 30 == 0 %]
        [% SET label_index = 1 %]
        [% UNLESS loop.first %]
            </span>
        [% END %]
        <span class="page">
    [% END %]

    <div class="label label[% label_index %]">
        [% item.biblio.title %]

        <br/>

        [% IF item.barcode %]
            <img src="/cgi-bin/koha/svc/barcode?barcode=[% item.barcode %]&type=Matrix2of5" />
        [% END %]

        <br/>

        [% item.itemnumber %]
    </div>
    [% IF loop.last %]</span>[% END %]
    [% SET label_index = label_index + 1 %]
[% END %]
```