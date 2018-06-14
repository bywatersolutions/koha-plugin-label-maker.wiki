Template:

```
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