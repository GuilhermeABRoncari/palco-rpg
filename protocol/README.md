# Protocolo público v0 — rascunho

O arquivo `scene.example.json` demonstra somente o estado visual permitido ao receptor. Não contém notas privadas. IDs de recursos são referências lógicas, não caminhos de arquivos. Os recursos demonstrativos ainda não estão incluídos.

## Comandos propostos
- `pair`: estabelecer sessão mediante código temporário.
- `prepare`: enviar snapshot e manifesto (id, mediaType, byteLength, sha256) dos recursos.
- `ready`: receptor confirma revisão carregada; erros identificam recurso e causa.
- `present`: tornar ativa uma revisão pronta.
- `blackout`: exibir preto ou retornar à cena ativa, sem apagar estado.
- `getState`: consultar revisão e estado exibidos após reconexão.

Mensagens carregam `protocolVersion`, `requestId`, `sessionId`, `type` e `payload`. Comandos posteriores ao pareamento exigem autorização da sessão. Não incluir segredos de pareamento em logs. O transporte e a autenticação serão implementados no M1.

Posições x/y usam a origem superior esquerda do quadro lógico; width/height são frações do quadro. zIndex ordena camadas. Valores finitos, dimensões positivas e opacidade entre 0 e 1. O receptor deve rejeitar versões desconhecidas, IDs duplicados e recursos não validados. `visible` afeta só o conteúdo visual. Não enviar o objeto de campanha inteiro.
