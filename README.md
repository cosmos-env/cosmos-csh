# cosmos-csh

C Shell for Cosmos: C-like syntax.

Atlas package `com.cosmos.shell.csh` (`kind: shell`). Install and switch in Cosmos tty1:

```sh
atlas install csh
os shell set csh
```

The prompt template (`%`, upstream default: `%`) lives in `app/shell.json` and is applied
by the Cosmos shell when this package is installed. Features: c-style-syntax, variables.

Default config upstream ada di folder `.config/` repo ini (salinan terpasang ada di `app/.config/`).
