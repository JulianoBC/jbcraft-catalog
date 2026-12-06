# JBCraft Catalog

Catalogo assinado (Ed25519) dos apps do JBCraft Multiapps. `catalog.json` +
`catalog.json.sig` sao regenerados pelo workflow `rebuild.yml` a cada
`repository_dispatch` `app-released` ou `workflow_dispatch` manual.

- Catalogo vazio e valido: apps entram via releases dos repos filhos.
- A chave privada NAO esta aqui — vive no secret `CATALOG_SIGNING_KEY`.
- `public.key` e a chave publica (hex, 32 bytes) de verificacao.
