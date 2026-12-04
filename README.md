# AsciiReq licenses

This repository holds the license texts applied to the
[AsciiReq](https://github.com/AsciiReq) projects.

AsciiReq projects are dual-licensed, because they contain two kinds of
artifacts:

| Artifacts | License | License file | SPDX identifier |
|---|---|---|---|
| Specification documents (`.adoc` files, e.g. the AsciiReq specification) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [`LICENSE-CC-BY-4.0.txt`](LICENSE-CC-BY-4.0.txt) | `CC-BY-4.0` |
| Code and scripts (e.g. the publish scripts) | [MIT](https://opensource.org/license/mit) | [`LICENSE-MIT.txt`](LICENSE-MIT.txt) | `MIT` |

Creative Commons licenses are not recommended for software, so the scripts
are licensed under MIT; the specification documents, which are prose, are
licensed under CC BY 4.0.

## Attribution marking

The following marking was generated with the
[CC License Chooser](https://creativecommons.org/chooser/):

> **"AsciiReq"** © 2026 by [alxroyer](https://github.com/alxroyer) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
>
> Work: <https://github.com/AsciiReq> — Creator profile: <https://github.com/alxroyer>

HTML snippet to mark a work with CC BY 4.0:

```html
<p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/">
<a property="dct:title" rel="cc:attributionURL" href="https://github.com/AsciiReq">AsciiReq</a>
© 2026 by <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://github.com/alxroyer">alxroyer</a>
is licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
</p>
```

## Using these licenses in an AsciiReq project

- Copy `LICENSE-CC-BY-4.0.txt` into projects containing specification
  documents, and reference it from their README.
- Copy `LICENSE-MIT.txt` (MIT) into projects containing code or scripts, and set
  `"license": "MIT"` in their `package.json` when applicable.
- Add the matching `SPDX-License-Identifier` to each file.
