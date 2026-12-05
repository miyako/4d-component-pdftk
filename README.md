# 4d-component-pdftk
4D component of [pdftk](https://www.pdflabs.com/tools/pdftk-server/)

updated for El Capitan:

c.f
* https://stackoverflow.com/questions/32505951/pdftk-server-on-os-x-10-11
* https://qiita.com/keitasumiya/items/83756caf2865291707fb

As of 2020-08-07, the [download link for Mac](https://www.pdflabs.com/tools/pdftk-server/) is 

https://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/pdftk_server-2.02-mac_osx-10.6-setup.pkg

but there is an alternative for El Capitan

https://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/pdftk_server-2.02-mac_osx-10.11-setup.pkg

Platforms
---

### macOS (Intel)

No extra setup. The bundled ``pdftk`` (2.02, x86_64, signed and notarised) runs directly.

### macOS (Apple silicon / arm64)

The bundled ``pdftk`` is an **x86_64-only** build, so it requires [Rosetta 2](https://support.apple.com/en-us/102527) on Apple silicon Macs. Install it once per machine:

```
$ softwareupdate --install-rosetta --agree-to-license
```

Without Rosetta 2 every ``pdftk_*`` call fails with ``Bad CPU type in executable`` (``posix_spawnp`` error, exit code 126), because the component launches the helper as a separate process. After installing Rosetta 2 the helper runs transparently, even when 4D itself is a native arm64 application; no translation of 4D is required. The pdftk 2.02 feature set is complete under Rosetta, only throughput is reduced.

If Rosetta 2 cannot be installed (e.g. a locked-down fleet), install [pdftk-java](https://gitlab.com/pdftk-java/pdftk) (``brew install pdftk-java``, requires a JDK) and replace ``pdftk.4dbase/pdftk/MacOS/pdftk`` with a wrapper script that execs the ``pdftk`` launcher of pdftk-java. Note that pdftk-java is a reimplementation, not a byte-for-byte clone of pdftk 2.02.

### Windows

The bundled ``pdftk.exe`` is a 32-bit executable and needs ``libiconv2.dll``, which ships next to it. Keep the two files together in ``pdftk.4dbase/pdftk/Windows/``.

#### "Missing module" dialog

If 4D reports a missing module right after the database is opened (before any pdftk call), the database language does not match the installed 4D application, typically a database created with the Japanese version opened in an English/German 4D or vice versa. Align the database language in the database settings with the 4D application, then restart 4D. This is unrelated to pdftk itself.

Examples
---

```
pdf:=pdftk_cat (params)
```

param|type|description
------------|------------|----
params|OBJECT|see below
pdf|BLOB|result

* properties for ``params``

property|type|description
------------|------------|----
in|ARRAY OBJECT|see below
encrypt|TEXT|``40bit`` or ``128bit`` (default)
owner_pw|TEXT|owner password
user_pw|TEXT|user password
allow|TEXT|combination of ``printing``, ``degradedprinting``, ``modifycontents``, ``assembly``, ``copycontents``, ``screenreaders``, ``modifyannotations``, ``fillin``, ``allfeatures``
options|TEXT|combination of ``flatten``, ``need_appearances``, ``compress``, ``uncompress``, ``keep_first_id``, ``keep_final_id``, ``drop_xfa``

* properties for ``in``

property|type|description
------------|------------|----
path|TEXT|file path
range|TEXT|range, qualifier, rotation
input_pw|TEXT|password

```
$path:=Get 4D folder(Current resources folder)+"sample.pdf"

C_OBJECT($params)

  //input PDF files
ARRAY OBJECT($in;2)
OB SET($in{1};"path";$path;"range";"1")
OB SET($in{2};"path";$path;"range";"1east")
OB SET ARRAY($params;"in";$in)

  //encrypt_40bit | encrypt_128bit
OB SET($params;\
"encrypt";"128bit";\
"owner_pw";"opass";\
"user_pw";"upass";\
"allow";"printing,fillin")

  //other options
OB SET($params;\
"options";"flatten,need_appearances,compress,keep_first_id,drop_xfa")

$pdf:=pdftk_cat ($params)

BLOB TO DOCUMENT(System folder(Desktop)+"cat.pdf";$pdf)
```

```
pdf:=pdftk_fill_form (params;fdf)
```

param|type|description
------------|------------|----
params|OBJECT|see below
fdf|BLOB|``fdf`` or ``xfdf``
pdf|BLOB|result

* properties for ``params``

property|type|description
------------|------------|----
path|TEXT|file path
input_pw|TEXT|password
options|TEXT|combination of ``flatten``, ``need_appearances``

* The components has helper functions to construct ``fdf`` or ``xfdf``

Both are Unicode aware, but it seems the filled form values on Mac Preview only appear when the user clicks the field (or re-saves the document as PDF).

* pdftk_make_fdf

```
C_OBJECT($params)

ARRAY OBJECT($fields;3)
OB SET($fields{1};"name";"Name_Last";"value";"miyako")
OB SET($fields{2};"name";"Name_First";"value";"keisuke")
OB SET ARRAY($params;"fields";$fields)

$fdf:=pdftk_make_fdf ($params)

$pdf:=pdftk_fill_form ($params;$fdf)
$path:=System folder(Desktop)+"fill_form.pdf"
BLOB TO DOCUMENT($path;$pdf)
```

* pdftk_make_xfdf

```
C_OBJECT($params)

ARRAY OBJECT($fields;3)
OB SET($fields{1};"name";"Name_Last";"value";"miyako")
OB SET($fields{2};"name";"Name_First";"value";"keisuke")
OB SET ARRAY($params;"fields";$fields)

$fdf:=pdftk_make_xfdf ($params)

$pdf:=pdftk_fill_form ($params;$fdf)
$path:=System folder(Desktop)+"fill_form.pdf"
BLOB TO DOCUMENT($path;$pdf)
```

